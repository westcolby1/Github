# Personal Voice Assistant — iOS Shortcut + Claude API

A serverless "Hey Siri" assistant for Apple Reminders and Calendar, built entirely
in the Shortcuts app. No server, no Railway/Render — the Shortcut calls the
Anthropic API directly and interprets the JSON it gets back.

**How it works, end to end:**

1. You say the trigger phrase → Siri launches the Shortcut.
2. The Shortcut asks you to dictate your actual request (e.g. "remind me to call the dentist Thursday morning").
3. The Shortcut sends that text, plus today's date, to Claude via `Get Contents of URL`.
4. Claude replies with **one clean JSON object** describing the action (add reminder, add event, list reminders, list events) and all its parameters.
5. The Shortcut reads that JSON and calls the matching native action — `Add New Reminder`, `Add New Event`, `Find Reminders`, or `Find Calendar Events`.
6. The Shortcut speaks a confirmation back to you.

> **Honest limitation:** iOS Shortcuts cannot capture open-ended free speech as
> part of the Siri *invocation phrase* itself — "Hey Siri, Aria, remind me to
> call the dentist" won't get "remind me to call the dentist" passed in as one
> breath. What you build here is a **two-step voice interaction**: you say
> "Hey Siri, Aria," Siri launches the shortcut, and the shortcut immediately
> starts listening (`Dictate Text`) for your actual request. It feels almost
> as fast as one breath in practice, but it is technically two turns. Getting
> true single-utterance parsing requires writing a custom Siri App Intent in
> Xcode, which is out of scope for "build it by hand in the Shortcuts app."

---

## 1. The system prompt

This is the exact text you'll put in the Shortcut's request body as the `system`
field. The `{{TODAY_DATE}}`, `{{TODAY_WEEKDAY}}`, and `{{NOW_TIME}}` placeholders
are things *you* will replace with live Shortcuts variables when you build the
request (Part 3 shows exactly how) — don't type the literal `{{...}}` text into
the API call itself.

```
You are a natural-language parser for a personal voice assistant. Today's date is {{TODAY_DATE}} ({{TODAY_WEEKDAY}}), and the current time is {{NOW_TIME}}. Use this to resolve any relative dates the user mentions.

Your only job is to convert the user's spoken request into a single JSON object describing one action. Do not answer the request, do not add commentary, do not explain yourself, and do not wrap the JSON in markdown code fences or any other text. Output ONLY the JSON object and nothing else — your entire response must be valid JSON starting with { and ending with }.

The JSON object must always have exactly these seven keys. Use an empty string "" for any key that doesn't apply to this action — never omit a key.

- "action": one of "add_reminder", "add_event", "list_reminders", "list_events"
- "title": the reminder or event title, written cleanly (e.g. "Call the dentist", not "call the dentist"). Empty string for list_reminders and list_events.
- "notes": any extra detail the user mentioned that isn't the title (empty string if none)
- "start_date": for add_reminder, the due date/time. For add_event, the start date/time. For list_reminders and list_events, the start of the date range to search. ALWAYS write this as an unambiguous date and time in exactly this format: "Month D, YYYY at H:MM AM/PM" — for example "July 16, 2026 at 9:00 AM". Always include the full year.
- "end_date": for add_event, the end date/time (same format as start_date). For list_reminders and list_events, the end of the date range to search. Empty string for add_reminder.
- "list_name": the Reminders list name if the user names one specifically (e.g. "Groceries", "Work"). Empty string if they don't say a list.
- "calendar_name": the Calendar name if the user names one specifically (e.g. "Personal", "Family"). Empty string if they don't say a calendar.

Rules for resolving times of day:
- "morning" = 9:00 AM
- "afternoon" = 2:00 PM
- "evening" = 6:00 PM
- "night" = 9:00 PM
- "noon" = 12:00 PM
- "midnight" = 12:00 AM
- If a reminder is given a date but absolutely no time of day, use 9:00 AM.
- If an event is given no duration or end time, set end_date to exactly 1 hour after start_date.
- Resolve relative dates ("today", "tomorrow", "next Friday", "the 1st", "in 3 days") against today's date given above. "The 1st" with no month named means the next occurrence of the 1st of a month, in the future.
- For list_events or list_reminders about a single day ("today", "tomorrow", "on Friday"), set start_date to 12:00 AM that day and end_date to 11:59 PM that same day.
- For list_events or list_reminders about "this week", set start_date to today at 12:00 AM and end_date to 7 days from today at 11:59 PM.

Examples:

User: "remind me to call the dentist Thursday morning"
{"action":"add_reminder","title":"Call the dentist","notes":"","start_date":"July 16, 2026 at 9:00 AM","end_date":"","list_name":"","calendar_name":""}

User: "add a reminder to pay rent on the 1st"
{"action":"add_reminder","title":"Pay rent","notes":"","start_date":"August 1, 2026 at 9:00 AM","end_date":"","list_name":"","calendar_name":""}

User: "schedule lunch with Dave Friday at noon"
{"action":"add_event","title":"Lunch with Dave","notes":"","start_date":"July 17, 2026 at 12:00 PM","end_date":"July 17, 2026 at 1:00 PM","list_name":"","calendar_name":""}

User: "what's on my calendar tomorrow"
{"action":"list_events","title":"","notes":"","start_date":"July 14, 2026 at 12:00 AM","end_date":"July 14, 2026 at 11:59 PM","list_name":"","calendar_name":""}

User: "what reminders do I have this week"
{"action":"list_reminders","title":"","notes":"","start_date":"July 13, 2026 at 12:00 AM","end_date":"July 20, 2026 at 11:59 PM","list_name":"","calendar_name":""}

Respond with only the JSON object, nothing else.
```

Keep every field present in every response (even if empty) — this is what lets
the Shortcut read the same seven `Get Dictionary Value` steps every time
without branching logic just to check "does this key exist."

---

## 2. The exact Anthropic API request

| | |
|---|---|
| **Endpoint** | `https://api.anthropic.com/v1/messages` |
| **Method** | `POST` |
| **Headers** | `x-api-key: YOUR_API_KEY` <br> `anthropic-version: 2023-06-01` <br> `content-type: application/json` |
| **Model** | `claude-sonnet-5` |

**JSON body shape:**

```json
{
  "model": "claude-sonnet-5",
  "max_tokens": 512,
  "system": "<the system prompt above, with today's date spliced in>",
  "messages": [
    {
      "role": "user",
      "content": "<the text you just dictated>"
    }
  ]
}
```

Claude's response is a JSON object shaped like this — note that the JSON
you actually want is *inside* `content[0].text` as a string, so you have to
unwrap it once:

```json
{
  "id": "msg_...",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "{\"action\":\"add_reminder\",\"title\":\"Call the dentist\", ...}"
    }
  ],
  "model": "claude-sonnet-5",
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 512, "output_tokens": 48 }
}
```

Part 3 walks through unwrapping `content[0].text` and parsing it as its own
JSON dictionary.

**Get your API key:** [console.anthropic.com](https://console.anthropic.com) →
Settings → API Keys → Create Key. Treat it like a password — anyone with it
can spend your API credits.

---

## 3. Building the Shortcut, tap by tap

Open the **Shortcuts** app → tap **+** (top right) → name it something you'll
remember (e.g. "Aria"). You'll add the actions below **in this exact order**.
To add an action: tap **+ Add Action**, then search by the bolded name.

Action names can shift slightly between iOS versions — if you can't find an
exact match, search the keywords in the description and pick the closest one;
the fields work the same way.

### Step 1 — Capture what you say

1. Add **Dictate Text**.
   - Language: your language.
   - Stop Listening: "After Pause" (default is fine).
   - This creates a variable called **Dictated Text**. That's your spoken command.

### Step 2 — Build today's date info

2. Add **Current Date**. (No configuration needed — it produces a **Current Date** variable.)
3. Add **Format Date**. Set its input to the **Current Date** variable from step 2.
   - Format: choose **Custom**, and enter: `MMMM d, yyyy`
   - Rename this variable (tap the variable's output, choose "Rename Variable") to **TodayDateText**.
4. Add another **Format Date**, input again the **Current Date** variable.
   - Format: Custom → `EEEE` (this gives the weekday name, e.g. "Thursday")
   - Rename to **TodayWeekdayText**.
5. Add another **Format Date**, input the **Current Date** variable.
   - Format: Custom → `h:mm a` (e.g. "6:42 PM")
   - Rename to **NowTimeText**.

### Step 3 — Build the system prompt with the date spliced in

6. Add a **Text** action. Tap into the text box and paste the full system
   prompt from Part 1 — but instead of typing `{{TODAY_DATE}}` etc., delete
   those placeholders and, at each of those three spots, tap the little
   **variable-insertion icon** (or type `{{` if Shortcuts shows the variable
   picker) and insert your **TodayDateText**, **TodayWeekdayText**, and
   **NowTimeText** variables directly inline in the sentence:

   > "Today's date is `[TodayDateText]` (`[TodayWeekdayText]`), and the
   > current time is `[NowTimeText]`."

   Rename this Text action's output variable to **SystemPromptText**.

### Step 4 — Call the Claude API

7. Add **Get Contents of URL**.
   - **URL:** `https://api.anthropic.com/v1/messages`
   - **Method:** tap "Show More" → set Method to **POST**
   - **Headers:** add three headers (tap "Add new field" under Headers):
     - `x-api-key` → your Anthropic API key
     - `anthropic-version` → `2023-06-01`
     - `content-type` → `application/json`
   - **Request Body:** set the type to **JSON**. Build these fields with
     "Add new field":
     - `model` (Text) → `claude-sonnet-5`
     - `max_tokens` (Number) → `512`
     - `system` (Text) → tap the field, insert your **SystemPromptText** variable
     - `messages` (Array) → tap "Add new field" and add one item of type
       **Dictionary** inside the array. Inside that dictionary add:
       - `role` (Text) → `user`
       - `content` (Text) → insert your **Dictated Text** variable from Step 1

   Rename this action's output to **ClaudeResponse**.

### Step 5 — Unwrap Claude's JSON

8. Add **Get Dictionary from Input**, input = **ClaudeResponse**. Rename output to **ResponseDict**.
9. Add **Get Dictionary Value**, Get Value for key `content`, from **ResponseDict**. Rename to **ContentArray**.
10. Add **Get Item from List**, input = **ContentArray**, Get **First Item**. Rename to **FirstContentBlock**.
11. Add **Get Dictionary Value**, Get Value for key `text`, from **FirstContentBlock**. Rename to **ActionJSONText**.

    This is the JSON string Claude generated, e.g.
    `{"action":"add_reminder","title":"Call the dentist",...}`.

12. Add **Get Dictionary from Input**, input = **ActionJSONText**. Rename to **ActionDict**.

### Step 6 — Pull out each field

Add six **Get Dictionary Value** actions, all with input = **ActionDict**,
one per key, and rename each output as shown:

| Get Value for key | Rename output to |
|---|---|
| `action` | **ActionType** |
| `title` | **ItemTitle** |
| `notes` | **ItemNotes** |
| `start_date` | **StartDateText** |
| `end_date` | **EndDateText** |
| `list_name` | **ListName** |
| `calendar_name` | **CalendarName** |

(That's seven rows — add all seven `Get Dictionary Value` actions.)

### Step 7 — Convert the date text into a real Date

13. Add **Get Dates from Input** (this action may show as "Detect Dates" in
    some iOS versions), input = **StartDateText**. Rename output to **StartDate**.
    Because the system prompt forces the format "July 16, 2026 at 9:00 AM",
    this action reliably detects it as a single date.
14. Add another **Get Dates from Input**, input = **EndDateText**. Rename to **EndDate**.
    (This will be empty/blank when the action is `add_reminder` — that's fine, it's unused in that branch.)

### Step 8 — Branch on the action type

15. Add an **If** action. Condition: **ActionType** *equals* `add_reminder`.

    **Inside the If branch:**
    - Add **Add New Reminder**.
      - Title → **ItemTitle**
      - Notes → **ItemNotes**
      - List → tap "Show More" → List → **ListName** (if you left this blank in your voice command, Shortcuts will use your default list automatically)
      - Due Date → tap "Show More" → Due Date → **StartDate**
    - Add **Speak Text**: `"Reminder added: " + ItemTitle` (build this by inserting the **ItemTitle** variable inline into a sentence, e.g. "Reminder added: [ItemTitle]")

16. Tap **Add Otherwise** on the same If block. Add another **If** action
    inside that Otherwise, condition: **ActionType** *equals* `add_event`.

    **Inside this inner If:**
    - Add **Add New Event**.
      - Title → **ItemTitle**
      - Start Date → **StartDate**
      - End Date → **EndDate**
      - Calendar → tap "Show More" → Calendar → **CalendarName**
      - Notes → tap "Show More" → Notes → **ItemNotes**
    - Add **Speak Text**: `"Event added: " + ItemTitle` (insert the variable inline as above)

    **Add Otherwise** on this inner If. Add another **If**, condition:
    **ActionType** *equals* `list_reminders`.

    **Inside this If:**
    - Add **Find Reminders**.
      - Tap "Add Filter" → set filter: **Due Date** is between **StartDate** and **EndDate**.
      - If you want to also filter by list, add another filter: **List** is **ListName** (only if ListName isn't blank — see the note below).
    - Add **Count Items** using the Find Reminders result — rename to **ReminderCount**.
    - Add **Speak Text**: build a sentence like "You have [ReminderCount] reminders in that time. [Find Reminders result]" — Shortcuts will read out each reminder's title when you insert the **Find Reminders** result variable directly into the Speak Text field, since Shortcuts auto-lists items from a list variable spoken as text.

    **Add Otherwise** (this covers `list_events`, the last remaining case):

    **Inside this final Otherwise:**
    - Add **Find Calendar Events**.
      - Add Filter: **Start Date** is after **StartDate**.
      - Add Filter: **Start Date** is before **EndDate**.
      - If Calendar was named, add Filter: **Calendars** includes **CalendarName**.
    - Add **Speak Text**: "You have [Count of Find Calendar Events result] events. [Find Calendar Events result]"

17. Add **End If** to close out (Shortcuts adds these automatically as you nest If/Otherwise blocks — just make sure every If you opened is closed).

> **Note on optional list/calendar names:** if the user didn't name a list or
> calendar, `ListName`/`CalendarName` will be empty strings, and leaving those
> filter/field values pointed at an empty variable is safe in Shortcuts — the
> `Add New Reminder` and `Add New Event` actions fall back to your default
> list/calendar when the field is blank, and the `Find Reminders` /
> `Find Calendar Events` filters can simply be skipped by not adding that
> filter row in the first place if you'd rather keep it simple.

### Testing it

Before wiring up Siri, tap the **Play** button (▶) at the bottom of the editor
a few times with different phrases dictated, and watch each variable's value
appear so you can catch mistakes early — this is much faster than debugging
through Siri.

---

## 4. Wiring up "Hey Siri, [name]"

1. In the Shortcut editor, tap the **settings icon** (⋯ or the info button) at the top.
2. Tap **Add to Siri**.
3. Record a custom invocation phrase — this is your assistant's "name," e.g.
   "Hey Aria" or just "Aria." Siri will now respond to **"Hey Siri, Aria"**.
4. Tap **Done**.

That's it — no separate Siri Shortcut app or automation needed. Saying
"Hey Siri, Aria" launches the shortcut, which immediately starts the
**Dictate Text** step and listens for your actual request.

**Optional polish:**
- Turn off "Show When Run" in the shortcut's settings so it runs silently/hands-free without opening the Shortcuts app UI, once you trust it.
- Give the shortcut an icon/color from the settings screen so it's easy to find in your list of shortcuts.

---

## Cost note

Each request is small (a short system prompt plus one line of dictated text)
and Claude Sonnet 5 is priced per million tokens, so this will cost a small
fraction of a cent per command — realistically pennies a month for typical
personal use.

# Telegram Barber Booking Bot

A portfolio project containing an n8n workflow that provides Telegram-based barber shop information and records appointment requests in Google Sheets.

## Project overview

This workflow receives Telegram messages, routes supported commands through an n8n Switch node, and sends replies with the Telegram node. It can present prices, working hours, location, welcome information, a booking prompt, and an invalid-format response. Appointment details are appended to a Google Sheet.

The exported workflow is inactive and contains no credentials or private integration identifiers. Configure credentials and placeholders inside n8n after importing.

## Appointment booking

Send `book` to receive instructions, then reply using:

```text
Name | Date | Time
```

Example:

```text
Alex | 28 April | 10 AM
```

The workflow splits the message at each `|` character:

1. The first segment becomes `Name`.
2. The second segment becomes `Date`.
3. The third segment becomes `Time`.

It also appends the Telegram chat ID and a timestamp generated for the `Asia/Kolkata` timezone. After the Google Sheets append operation succeeds, the workflow sends a booking confirmation containing the name, time, and chat ID.

## Telegram commands

| Command | Response |
| --- | --- |
| `book` | Displays the appointment Name \| Date \| Time format |
| `timings` | Displays working hours |
| `prices` | Displays the configured price list |
| `location` | Displays shop location information |
| `hi` | Displays the welcome message |
| `/start` | Displays the welcome message |
| `Name \| Date \| Time` | Appends the booking to Google Sheets |
| Other text | Displays the invalid-format response |

The Switch node routes messages containing `|` to the Google Sheets append branch. The separate duplicate pipe-condition branch currently has no downstream connection in the exported workflow.

## Booking data flow

```text
Telegram user
  -> Telegram Trigger
  -> IF node
  -> Switch node
  -> Google Sheets append row
  -> Telegram confirmation
```

For recognized text and commands, the Switch sends the Telegram payload directly to the appropriate response node. The workflow intentionally does not validate date or time values, check appointment availability, prevent duplicate requests, or send calendar invitations.

## Google Sheets integration

The `Append row in sheet1` node appends these columns:

| Column | Source |
| --- | --- |
| Name | First pipe-separated segment |
| Date | Second pipe-separated segment |
| Time | Third pipe-separated segment |
| Chat ID | Telegram message chat ID |
| Timestamp | India locale/Kolkata timezone timestamp |

Before activation, replace `[GOOGLE_SHEET_ID]` and `[GOOGLE_SHEET_NAME]` in the Google Sheets node. Create matching sheet headers for Name, Date, Time, Chat ID, and Timestamp.

## Technologies used

- n8n workflow automation
- Telegram Bot API and Telegram Trigger node
- Google Sheets node
- JavaScript expressions used by n8n
- JSON workflow export

## Workflow architecture

- **Telegram Trigger:** receives Telegram messages.
- **IF:** filters incoming Telegram content before routing.
- **Switch:** matches book, timings, prices, location, hi, pipe-separated booking text, `/start`, and fallback output.
- **Telegram response nodes:** send information, booking instructions, confirmations, welcome messages, or invalid-format replies.
- **Google Sheets node:** appends appointment fields.

The original node names, expressions, positions, parameters, and connections are preserved in `workflow.json` as closely as the account-specific values allow.

## Setup and import

1. Install n8n locally or use an n8n instance.
2. Create a Telegram bot with BotFather and obtain a bot token.
3. Create a Google Sheet with the required booking headers.
4. In n8n, create Telegram and Google Sheets credentials.
5. Import `workflow.json` with **Import from File**.
6. Assign the Telegram credentials to all Telegram nodes and Trigger.
7. Assign the Google Sheets credential to the append node.
8. Replace `[GOOGLE_SHEET_ID]` and `[GOOGLE_SHEET_NAME]` with real values.
9. Replace `[BARBER_SHOP_NAME]`, `[BARBER_PHONE_NUMBER]`, `[CITY]`, and `[GOOGLE_MAPS_URL]` in the response text.
10. Test in n8n with webhook/execution testing.
11. Verify that the workflow remains inactive until final testing is complete.
12. Activate the workflow only after configuration is complete.

## Credential configuration

This public export intentionally excludes:

- Telegram credential objects and IDs
- Google Sheets credential objects and IDs
- n8n webhook IDs
- Google Sheets document IDs and URLs
- n8n instance and workflow metadata
- Account-specific names and private business details

Add credentials only inside n8n. Do not commit exported credentials or bot tokens.

## Known limitations

- The workflow does not validate that a submitted date or time is usable.
- It does not check availability or prevent double bookings.
- It does not verify the exact number of pipe-separated fields.
- Messages containing `|` route to the appointment append operation, regardless of whether all fields are valid.
- The workflow does not collect the appointment service or service price.
- There is no persistence or lookup for existing Telegram conversations.
- The IF-node condition and fallback branches should be tested because routing behavior depends on n8n runtime data and node output indexes.
- Telegram chat IDs are stored in Google Sheets.

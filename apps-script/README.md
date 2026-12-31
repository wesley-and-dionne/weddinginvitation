# Wedding RSVP backend

This script connects the RSVP and accommodation-interest pages to one private Google Sheets file. The same file contains `Bride Guests`, `Groom Guests`, an automatically maintained `Confirmed Guests` compilation sheet, a `Table Plan` seating worksheet, and a separate `Hotel Interest` sheet.

## Columns

'token', 'partyNameEnglish', 'partyNameChinese', 'preferredLanguage', 'seats', 'teaInvited', 'invitationUrl', 'response', 'attendeeCount', 'guestOne', 'guestTwo', 'guestThree', 'guestFour', 'guestFive', 'teaAttendance', 'dietary', 'notes', 'responseLanguage', 'submittedAt', 'lastUpdated'

The website stores response as only 'Yes' or 'No'. Chinese characters are supported in party names, guest names, dietary requirements, and notes.

## First setup

1. Open the private wedding guest-list Google Sheets file.
2. Open **Extensions → Apps Script**.
3. Paste 'Code.gs' into the Apps Script editor and save.
4. Return to the Sheet, refresh it, then choose **Wedding RSVP → Set up wedding sheets**.
5. The script creates and formats separate `Bride Guests`, `Groom Guests`, `Confirmed Guests`, `Table Plan`, and `Hotel Interest` sheets inside the same file.
6. Add each invitation party to the appropriate sheet. Use a different row for each family or guest group.
7. Type `zh` in `preferredLanguage` for Chinese and `en` for English. Set `seats` from 1 to 5, and tick `teaInvited` where applicable.
8. Copy the generated `invitationUrl` from each row when sending invitations.

Running setup installs an authorized edit trigger. Tokens and invitation links then generate automatically when either guest sheet is updated.

When a party submits `Yes`, they can select any number of attending guests from 1 up to the `seats` value on their invitation. `Confirmed Guests` then receives one row per attending guest with the bride/groom side, party names, guest name, tea ceremony response, dietary requirements, notes, and submission time. A resubmission can change the attendance count and replaces that party's compiled rows. Changing the RSVP to `No` removes those rows from the compilation while preserving the original RSVP record.

`Table Plan` rebuilds automatically after each RSVP submission. It shows the recommended number of tables using 10 guests per table, flags any table at 11 guests as maximum capacity, and flags anything above 11 as over capacity. Assign table numbers manually in the `Guest assignments` section. Existing table assignments are preserved when the plan rebuilds. Use **Wedding RSVP → Rebuild table plan** after making manual changes or if you want to refresh it from the current confirmed list.

When a guest reopens the same personalised RSVP link, the website retrieves and displays their existing response. They can review the saved attendance choice, guest names, tea ceremony response, dietary requirements, and notes before submitting an update.

When an attending guest selects **Express interest** on the additional-information page, the accommodation form carries their invitation token and party details automatically. Submissions are added to the `Hotel Interest` sheet in the same spreadsheet. Submitting the form again updates the existing row for that invitation instead of creating a duplicate.

The accommodation form records the contact name, check-in and check-out dates, phone number, email address, number of guests, number of rooms, bed preference, optional requests, response language, and submission times. It does not request passport, identification, payment, or card details.

## Deploy

In Apps Script choose **Deploy → New deployment → Web app**. Set it to execute as you and allow anyone with the link to access it. Copy the `/exec` URL into `APPS_SCRIPT_URL` in both `rsvp.js` and `hotel-interest.js`.

Keep the Sheet private. Only the deployed web-app URL belongs in the website.

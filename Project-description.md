# Purpose

To help make monthly ministry/preaching planning easier.
Don't want to build this as a mobile app, since we want it to be as low-friction as possible, don't want to force users to install apps, etc

## Workflow

Here's how I see this working:

 * at the middle of each month, send a message (SMS/Whatsapp/etc - to be clarified later) to everyone (we'll call this a user) who is involved with preaching. The message will contain a link that opens a webpage with a calendar for the next month with all the preaching opportunities.
 * when opening the webpage with the calendar for the next month, by default the user will see all the "service/sermon" dates - he has to select what days he will not be available for (so by default we assume full availability)
 * before the end of the month, the app will message users that haven't filled in their availability, to prompt them to do so
 * at the end of the month, an admin of the app will see on the calendar all the submissions and will be able to click a button so the app will propose a valid preaching schedule, that validates all the constraints users filled in.
 * it should be possible to click the button again to see another variation. Also, via d&d, the admin will be able to modify the schedule (the app will be smart enough to only allow valid configurations)
 * after a valid schedule is generated, it will be published online, and a message will be sent to all users so they can see the planning.
 * 3-4 days before each sermon, each user (preacher) will be messaged with a soft reminder and a blessing and encouragement for the sermon to be preached.

## Messaging

 * for messaging, we need contact information for each user.
 * a message consists of a whatsapp or SMS message (or possibly email). I'd prefer Whatsapp message (via Whatsapp business API) since it's probably a lot cheaper than integrating a SMS provider (see twilio). For users that don't have whatsapp, we'll use SMS.

## Tech stack

to be discussed
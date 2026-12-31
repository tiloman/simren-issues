# Changelog

## v2.0.36 - 2026-12-31
- **FIX**: When a return is rejected because a comment is missing, the reported problem and the selected items are kept

## v2.0.35 - 2026-12-31
- **IMPROVEMENT**: Security and stability updates

## v2.0.34 - 2026-12-31
- **FIX**: Simren opens on the start page when launched from the home screen

## v2.0.31 - 2026-12-31
- **SECURITY**: Updated the login framework to a newer version that closes an open-redirect and an email-change issue

## v2.0.30 - 2026-12-31
- **SECURITY**: Updated several bundled build-time components to close known vulnerabilities

## v2.0.29 - 2026-12-31
- **SECURITY**: Updated the web server to a newer version that closes a denial-of-service vulnerability

## v2.0.28 - 2026-12-31
- **SECURITY**: The AI access consent screen now shows the full address a login is handed to, so a disguised app cannot pose as a trusted site

## v2.0.27 - 2026-12-31
- **SECURITY**: Rate limiting can no longer be bypassed by appending a format to the address

## v2.0.26 - 2026-12-31
- **FIX**: Statistics charts and other live-updating pages load again

## v2.0.25 - 2026-12-31
- **FIX**: Resource, room and item images are shown again

## v2.0.24 - 2026-12-31
- **SECURITY**: Single sign-on login details are no longer written to the server logs

## v2.0.23 - 2026-12-31
- **SECURITY**: Hardened a university single sign-on to reject logins whose assertion is not signed by the login provider

## v2.0.22 - 2026-12-31
- **SECURITY**: Updated several bundled components to close known security vulnerabilities

## v2.0.21 - 2026-12-31
- **SECURITY**: Updated the image-processing library to close several known vulnerabilities

## v2.0.20 - 2026-12-31
- **SECURITY**: Closed a weakness in the notifications area that could be misused to look up internal data

## v2.0.19 - 2026-12-31
- **SECURITY**: Booking and resource names shown on the dashboard are safely escaped, closing a cross-site scripting vulnerability

## v2.0.18 - 2026-12-31
- **IMPROVEMENT**: Hardened the application against common web attacks

## v2.0.17 - 2026-12-31
- **IMPROVEMENT**: Password managers and autofill recognise the fields when signing up in the new design

## v2.0.15 - 2026-12-31
- **IMPROVEMENT**: Security and stability updates

## v2.0.14 - 2026-12-31
- **FIX**: Admins receive the email about new registrations again

## v2.0.13 - 2026-12-31
- **IMPROVEMENT**: The booking history now shows who confirmed or cancelled a booking
- **FIX**: The booking history names the admin who approved an extension request instead of the person who asked for it

## v2.0.12 - 2026-12-31
- **FIX**: An outage of a university login provider no longer affects the rest of Simren; only logging in with that university is unavailable until it is back

## v2.0.11 - 2026-12-31
- **FEATURE**: Public-sector customers can enter their Leitweg-ID in the billing address and then receive every invoice additionally as an XRechnung
- **IMPROVEMENT**: The billing address now has a country
- **FIX**: Postcodes with a leading zero are shown correctly on invoices
- **FIX**: Invoice mails use the formal address for teams that chose it

## v2.0.10 - 2026-12-31
- **FIX**: Dropdowns with many entries (e.g. devices in a direct booking) show all entries again instead of stopping after 50
- **FIX**: The booking log counts resource admins who received an email as resource admins, no longer as users
- **FIX**: Booking lists show the number of comments you can see, internal comments included for admins
- **FIX**: Clicking a booking in the calendar of all bookings opens the booking
- **FIX**: Help links of resources can use https

## v2.0.9 - 2026-12-31
- **IMPROVEMENT**: Direct bookings now have a pickup location: choose it in the form (the default location is preselected), so they only show up at their own location on the dashboard

## v2.0.8 - 2026-12-31
- **FIX**: New design: a resource added to a running booking can be handed out again right from the booking, also for bookings of your own
- **IMPROVEMENT**: New design: "Edit" of a booking moved from the period card into the ⋯ menu, since it changes more than the period

## v2.0.7 - 2026-12-31
- **FIX**: In the new design, bookings can be duplicated again: from the booking list and from the menu of a booking
- **IMPROVEMENT**: New design: the site filters on the dashboard show the colour of their site again, and the selected site has a cross to remove the filter
- **IMPROVEMENT**: New design: on the dashboard, "Needs action" and the next business days now come before the statistics, and "Needs action" stands out in red or yellow

## v2.0.5 - 2026-12-31
- **IMPROVEMENT**: Adding a resource to a booking is much faster for teams with many resources
- **IMPROVEMENT**: The booking list shows the newest bookings first, the hand-out list the booking that starts next
- **IMPROVEMENT**: New design: resource images on a white background and in the familiar wide format

## v2.0.0 - 2026-12-31
- **FEATURE**: A completely new design for simren: clearer, more consistent and much easier to use on the phone. It can be switched on as an optional early preview in your settings and switched back at any time

## v1.2.136 - 2026-12-31
- **FIX**: Running bookings can be extended again in the edit dialog

## v1.2.135 - 2026-12-31
- **IMPROVEMENT**: When handing out resources, items can now also be found by inventory or serial number, e.g. with a barcode scanner

## v1.2.134 - 2026-12-31
- **IMPROVEMENT**: With single sign-on, your name, email address and roles are now taken over from your university login every time you sign in

## v1.2.133 - 2026-12-31
- **FIX**: Two people booking the last available item at the same moment can no longer both get it

## v1.2.132 - 2026-12-31
- **FIX**: Item pages open again when their history contains entries by deleted users

## v1.2.131 - 2026-12-31
- **SECURITY**: simren now only answers requests made to your own simren address

## v1.2.130 - 2026-12-31
- **IMPROVEMENT**: Prepared sign-in and bookings for the next platform update

## v1.2.129 - 2026-12-31
- **FIX**: Live updates, the cart and comments work again after the last update

## v1.2.128 - 2026-12-31
- **SECURITY**: Single sign-on now only accepts sign-ins started from your simren address

## v1.2.127 - 2026-12-31
- **SECURITY**: Updated the underlying platform to a newer version with security fixes

## v1.2.126 - 2026-12-31
- **FIX**: Removing a booking that was already removed (e.g. by double-clicking "remove" in the cart or from a second tab) no longer shows an error page

## v1.2.125 - 2026-12-31
- **SECURITY**: Uploaded images are now processed with stricter security rules to close a critical vulnerability

## v1.2.124 - 2026-12-31
- **SECURITY**: Updated several components to close known security vulnerabilities, including in single sign-on and in file uploads

## v1.2.123 - 2026-12-31
- **SECURITY**: Applied an important security update to the underlying platform

## v1.2.122 - 2026-12-31
- **FIX**: Handed-out resources are now always shown as unavailable. Previously, a check-out could be saved only partially (e.g. for bookings longer than the maximum loan period), so the booking was running while its items were still listed as available
- **FIX**: If a check-out cannot be completed, nothing is saved and the reason is shown

## v1.2.120 - 2026-12-31
- **FIX**: Rejecting a booking request now reliably sends the rejection email to the user, including the note from the dialog
- **FIX**: Users are notified by email when an admin deletes their upcoming booking
- **FIX**: Deleting or editing a booking no longer affects reminders and scheduled emails of other bookings
- **FIX**: Only admins can reject booking requests
- **IMPROVEMENT**: Deleted and rejected bookings show when and by whom they were removed instead of "This booking no longer exists", and deletions appear in the booking log

## v1.2.119 - 2026-12-31
- **FIX**: Single sign-on loads the certificates of the university login only over a secure connection

## v1.2.118 - 2026-12-31
- **FEATURE**: Teams using their own mail server are now notified when emails fail to send: the team owner receives a warning email (at most one per day) and the mail server page shows a notice until a test email succeeds
- **FIX**: Emails are no longer lost when the team's mail server temporarily refuses connections — delivery is retried over a longer period
- **IMPROVEMENT**: The "Action required" view in bookings now also lists invalid upcoming bookings
- **IMPROVEMENT**: The cart page updates automatically when resources are added to the cart in another window
- **FIX**: Several comments on a booking can be written in a row without reloading the page

## v1.2.114 - 2026-12-31
- **FIX**: Emails are no longer lost when the mail server temporarily rejects them — delivery is now retried over a longer period

## v1.2.113 - 2026-12-31
- **FIX**: The account sign-up page crashed instead of showing an error when the bot check failed

## v1.2.112 - 2026-12-31
- **IMPROVEMENT**: Team and account sign-up are now protected against bots with a captcha and rate limiting

## v1.2.111 - 2026-12-31
- **IMPROVEMENT**: More reliable updates — the new version only goes live once it responds, so deployments no longer cause brief interruptions

## v1.2.110 - 2026-12-31
- **FIX**: The item detail page crashed since v1.2.107 — items can be opened, edited and deleted again

## v1.2.109 - 2026-12-31
- **FIX**: Creating a blocked period without choosing which resources it applies to no longer breaks the blocked periods page — it now defaults to "individual selection"; existing broken entries are repaired automatically

## v1.2.108 - 2026-12-31
- **FIX**: Creating a blocked period no longer shows an error page when the list contains a blocked period whose creator was deleted — the list now shows "Deleted account" instead
- **FIX**: Booking details, booking mails and verifications no longer break when the admin who handed out, took back or verified was deleted

## v1.2.107 - 2026-12-31
- **FIX**: Items no longer get stuck as "not available": items that are removed while editing a hand-out and items from deleted bookings are marked as available again
- **FEATURE**: Admins can reset an item's availability directly on the item page if it ever gets stuck

## v1.2.106 - 2026-12-31
- **FEATURE**: Old bookings are now anonymized instead of deleted: after the configured retention period all personal data (user, comments, descriptions, signatures, logs) is removed, but the booking itself stays available for the statistics. Anonymized bookings no longer appear in booking lists (https://github.com/tiloman/simren-issues/issues/265)

## v1.2.105 - 2026-12-31
- **FEATURE**: The statistics page now has a global time range (presets, calendar years or custom dates) that applies to all charts and figures (https://github.com/tiloman/simren-issues/issues/220)
- **FEATURE**: New key figures on the statistics page: total bookings, total items handed out, active users, average/median resources per booking and average/median rental duration — with XML download (https://github.com/tiloman/simren-issues/issues/220)
- **IMPROVEMENT**: The bookings-per-week chart shows the weekly average for the selected period (https://github.com/tiloman/simren-issues/issues/220)

## v1.2.104 - 2026-12-31
- **FEATURE**: The "most active users" statistic can now hide team and resource admins with a single switch, so the list shows only regular users (https://github.com/tiloman/simren-issues/issues/188)

## v1.2.103 - 2026-12-31
- **FEATURE**: Teams can now set a grace period for late returns. Bookings only become overdue (resources disabled, notifications sent) once the grace period has passed, so slightly late returns no longer cause alarm (https://github.com/tiloman/simren-issues/issues/232)

## v1.2.102 - 2026-12-31
- **FEATURE**: Admins can now book outside the usual time limits (opening hours, lead time, off-times, buffer times and maximum duration) for the resources they manage. The date picker shows the regular options by default; a switch unlocks all dates and times when an exception is intended, and the booking then notes what deviates from the regular times (https://github.com/tiloman/simren-issues/issues/134)

## v1.2.101 - 2026-12-31
- **FIX**: The "your booking has ended" email is no longer sent twice (https://github.com/tiloman/simren-issues/issues/294)
- **FIX**: An overdue booking that has already passed its end no longer triggers an endless stream of overdue reminders or repeatedly deactivates its resource
- **FIX**: When a booking is deleted, a resource that was deactivated due to overdue status is now reactivated again
- **FIX**: Opening a booking that has since been deleted now shows a friendly notice instead of an error page

## v1.2.100 - 2026-12-31
- **FIX**: When the name-giving resource of a booking is swapped out for another, the booking now shows the name of a remaining resource instead of keeping the old one (https://github.com/tiloman/simren-issues/issues/284)

## v1.2.99 - 2026-12-31
- **FEATURE**: Resources can now store pickup info (e.g. passwords or FAQs). When such a resource is handed out, the info is automatically posted as a comment on the booking, so the user is notified by email and can reply right in the app (https://github.com/tiloman/simren-issues/issues/189)
- **IMPROVEMENT**: Refreshed the booking comments with a cleaner, more modern look (author avatars, clearer layout, tidier comment form)

## v1.2.98 - 2026-12-31
- **FEATURE**: Custom email templates now offer one-click placeholder buttons for the subject line, so subjects can include the name or booking dates too. The preview now also shows the subject (https://github.com/tiloman/simren-issues/issues/291)

## v1.2.97 - 2026-12-31
- **FEATURE**: When an admin picks a user in the cart, that user's internal comment is now shown (visible to admins only), just like in the direct booking (https://github.com/tiloman/simren-issues/issues/279)

## v1.2.96 - 2026-12-31
- **FIX**: The booking date variables in custom email templates now use the same long format as the default texts (weekday, written month, "Uhr") (https://github.com/tiloman/simren-issues/issues/290)

## v1.2.95 - 2026-12-31
- **FEATURE**: Packages now appear in their own section at the top of the resource list instead of being mixed into the categories (https://github.com/tiloman/simren-issues/issues/260)
- **FIX**: The category filter on the resource list no longer shows duplicate or empty entries

## v1.2.94 - 2026-12-31
- **FEATURE**: The user list now shows names as "last name, first name" with the email address in its own column, making it easier to find people (https://github.com/tiloman/simren-issues/issues/176)

## v1.2.93 - 2026-12-31
- **FEATURE**: Teams can now customize the texts of booking emails (subject and content, German and English) with their own wording and placeholders like name or booking date.

## v1.2.92 - 2026-12-31
- **FEATURE**: The booking log now records every automated email, including who received it (https://github.com/tiloman/simren-issues/issues/288)

## v1.2.91 - 2026-12-31
- **FIX**: Sorting and status filtering on the bookings list now work together instead of resetting each other (https://github.com/tiloman/simren-issues/issues/257)
- **FEATURE**: The bookings list can now be filtered by a concrete date range (von/bis) (https://github.com/tiloman/simren-issues/issues/257)

## v1.2.90 - 2026-12-31
- **FIX**: Booking update emails are no longer sent to the wrong user when changing the cart owner
- **FIX**: Selecting a user in the cart no longer triggers a premature "Booking updated" email

## v1.2.89 - 2026-12-31
- **FEATURE**: Teams can now choose between informal (du) and formal (Sie) address forms in settings

## v1.2.88 - 2026-12-31
- **FIX**: Availability check now happens when adding items to cart, not just when submitting the booking

## v1.2.87 - 2026-12-31
- **FIX**: Users with recent bookings are no longer marked as inactive, even if they haven't logged in themselves

## v1.2.86 - 2026-12-31
- **FIX**: Edit requests could silently disappear, leaving bookings stuck in extension request state

## v1.2.85 - 2026-12-31
- **FIX**: Changing cart owner no longer resets the description field
- **FIX**: "Booking created" popup no longer appears when changing cart owner
- **FIX**: Items added to a booking after check-in are now correctly marked as unavailable
- **FIX**: Admins can now delete cart bookings assigned to other users
- **FIX**: Copying a booking now carries over the original booking's user

## v1.2.84 - 2026-12-31
- **FIX**: Off times index crashes when `selection` is nil

## v1.2.83 - 2026-12-31
- **FIX**: Bookings with many resources caused duplicate item assignments during check-in (https://github.com/tiloman/simren-issues/issues/272)

## v1.2.82 - 2026-12-31
- **FIX**: Several minor issues
- **FEATURE**: Add custom colors to sites (https://github.com/tiloman/simren-issues/issues/261)

## v1.2.81 - 2026-12-31
- **IMPROVEMENT**: Redirect to booking after creating a direct booking
- **IMPROVEMENT**: Inline user select for changing the booking user
- **FIX**: Cart success modal was not displayed after changing the booking user
- **FIX**: Items removed during check-out were not released and remained unavailable

## v1.2.8 - 2026-12-31
**FEATURE**: Added Basket feature. From now on bookings will be created via basket.

## v1.2.72 - 2026-12-31
- **FIX**: Find invalid bookings job no longer crashes when user has been deleted
- **FIX**: Navbar policy no longer crashes when user is nil
- **FIX**: Booking details mail template no longer crashes when user has been deleted

## v1.2.71 - 2026-12-31
- **FIX**: Item detail page no longer crashes when linked bookings have been deleted

## v1.2.7 - 2026-12-31
- **FEATURE**: Save Bookings as draft
- **FEATURE**: Resolve bookings with state 'Problem' (https://github.com/tiloman/simren-issues/issues/222)
- **FIX**: Availability check for packages did not take into account a specific site

## v1.2.61 - 2026-12-31
- **FIX**: Fix datefilter for xml export

## v1.2.6 - 2026-12-31
- **FEATURE**: improved statistic graphs (new datefilter, bookings by article) (https://github.com/tiloman/simren-issues/issues/271)
- **FEATURE**: Add xml download for some statistics

## v1.2.51 - 2026-12-31
- **MAINTENANCE**: Security updates

## v1.2.5 - 2026-12-31
- **FEATURE**: refactor Site specific settings

## v1.2.4 - 2026-12-31
- **MISC**

## v1.2.3 - 2026-12-31
- **FEATURE**: Add site specific timegap and leadtime (Beta - hidden)

## v1.2.2 - 2026-12-31
- **FIX**: cancelled bookings were shown by mistake in dashboard overview (https://github.com/tiloman/simren-issues/issues/269 & https://github.com/tiloman/simren-issues/issues/224)

## v1.2.1 - 2026-12-31
- **FEATURE**: Ability to set default theme per team
- **FEATURE**: Add 'corporate' theme

## v1.2.0 - 2026-12-31
- **FEATURE**: Design improvements and seperated administration area. Set theme in personal settings

## v1.1.60 - 2026-12-31
- **FIX**: Bookings were not displayed in the dashboard table (https://github.com/tiloman/simren-issues/issues/256 & https://github.com/tiloman/simren-issues/issues/240)

## v1.1.59 - 2026-12-31
- **FIX**: Added missing libraries for image processing

## v1.1.58 - 2026-12-31
- **FIX**: fixes for direct booking
- **FEATURE**: Show more data in global overview

## v1.1.57 - 2026-12-31
- **MAINTENANCE**: Upgrade underlying platform

## v1.1.56 - 2026-12-31
- **MAINTENANCE**: Improve SVG Icon handling

## v1.1.55 - 2026-12-31
- **FEATURE**: Added display of handed out resources (items) count to statistics overview
- **IMPROVEMENT**: Reorganized statistics overview with sections "Gesamt" and "Letzte 30 Tage" for better clarity

## v1.1.54 - 2026-12-31
- **FIX**: Fixed duplicate sites appearing in statistics page site filter (https://github.com/tiloman/simren-issues/issues/252)
- **FIX**: Fixed statistics showing cancelled and destroyed bookings in all counts and charts (https://github.com/tiloman/simren-issues/issues/253)

## v1.1.53 - 2026-12-31
- **FEATURE**: added more filter to statistics page
- **IMPROVEMENT**: Remove booking filter from users view and add pagination to user view (https://github.com/tiloman/simren-issues/issues/249)
- **FEATURE**: Internal user comments are now displayed in direct booking form when a user is selected (https://github.com/tiloman/simren-issues/issues/251)
- **FEATURE**: Added sorting functionality for Type, Status, and Bookings columns in items index (https://github.com/tiloman/simren-issues/issues/225)
- **FIX**: Fixed an issue where bookings were not displayed in the dashboard day overview (https://github.com/tiloman/simren-issues/issues/240)

## v1.1.52 - 2026-12-31
- **MAINTENANCE**: Improve Icon handling

## v1.1.51 - 2026-12-31
- **FEATURE**: Add ability to change the booking while handing out items (https://github.com/tiloman/simren-issues/issues/54)

## v1.1.5 - 2025-09-11
- **FIX**: When editing a booking, the end date selection was set to the next business day after the selected start date (https://github.com/tiloman/simren-issues/issues/247)

## v1.1.45 - 2025-09-05
- **FEATURE**: Add Date to changelog
- **Maintenance**: Depedency updates and security improvements

## v1.1.44 - 2025-07-24
- **FIX**: Fixes an issue where a booking was faulty in edit request state (https://github.com/tiloman/simren-issues/issues/233)

## v1.1.43 - 2025-07-23
- **FIX**: Fix timestamp style for comments (https://github.com/tiloman/simren-issues/issues/244)

## v1.1.42 - 2025-07-21
- **FIX**: Fixed an issue for direct bookings in combination with required descriptions(https://github.com/tiloman/simren-issues/issues/237)
- **FIX**: Fixes an issue where start time could not be edited for upcoming bookings (https://github.com/tiloman/simren-issues/issues/243)

## v1.1.41 - 2025-07-17
- **FIX**: Fixed an issue where validation messages are not deleted properly (https://github.com/tiloman/simren-issues/issues/235)
- **FIX**: Sort resources alphabetically in direct booking view (https://github.com/tiloman/simren-issues/issues/238)

## v1.1.40 - 2025-07-01
- **FIX**: Fixed an issue where packages could be booked despite unavailable resources

## v1.1.39 - 2025-06-24
- **FEATURE**: Some style adjustments
- **FIX**: Sort by name in item view (https://github.com/tiloman/simren-issues/issues/225)

## v1.1.38 - 2025-06-17
- **FEATURE**: Show offtimes in dashboard table (https://github.com/tiloman/simren-issues/issues/223)
- **FIX**: Set end date to end of day for offtimes (https://github.com/tiloman/simren-issues/issues/205)

## v1.1.37 - 2025-06-16
- **FEATURE**: Added option to make booking description mandatory (https://github.com/tiloman/simren-issues/issues/228)

## v1.1.36 - 2025-06-02
- **Maintenance**: Depedency updates and security improvements

## v1.1.35 - 2025-05-27
- **FIX**: Validate that the new end date for an edit request differs from current end date. Also skip max duration validation for edit requests

## v1.1.34 - 2025-05-24
- **FIX**: Swagger file for api documentation was faulty

## v1.1.33 - 2025-05-20
- **FIX**: fixed an error where the timegap before booking was not being handled correctly for bookings with multiple articles per resource
- **FEATURE**: improved error handling
- **FIX**: maximum of simultaneous bookings for a device could not be set in form
- **FEATURE**: Show validation errors in booking view for invalid bookings

## v1.1.32 - 2025-05-09
- **FIX**: Fixed partially returned items being incorrectly disabled when booking becomes overdue (https://github.com/tiloman/simren-issues/issues/230)
- **MAINTENANCE**: Dependency updates

## v1.1.31 - 2025-04-23
- **FIX**: Fixed page reload issue after booking confirmation

## v1.1.3 - 2025-04-14
- **FEATURE**: Added Booking Log (https://github.com/tiloman/simren-issues/issues/216)
- **FIX**: Fixed incorrect checkout process for room resources

## v.1.1.26 - 2025-04-23
- **FEATURE**: Added more users and resources to statistics graph
- **FIX**: Fixed datepicker end date mismatch when editing bookings (https://github.com/tiloman/simren-issues/issues/210)
- **FEATURE**: Added 48-hour overdue booking reminder (https://github.com/tiloman/simren-issues/issues/217)
- **FIX**: Fixed inconsistency in calendar views for running bookings between resource and all-bookings view

## v1.1.25 - 2025-04-08
- **FIX**: Fixed day change issue when switching dashboard table view with today selected (https://github.com/tiloman/simren-issues/issues/211)
- **FIX**: Alphabetically sorted resources in statistics view (https://github.com/tiloman/simren-issues/issues/214)

## v1.1.24 - 2025-04-07
- **FEATURE**: Added resource count display in dashboard table (https://github.com/tiloman/simren-issues/issues/180)

## v1.1.23 - 2025-04-07
- **FIX**: Fixed "Show all resources" button resetting booking form values (https://github.com/tiloman/simren-issues/issues/112 & https://github.com/tiloman/simren-issues/issues/168)
- **FEATURE**: Support for WEBP images
- **FIX**: After deleting a booking the user was not redirected to bookings path (https://github.com/tiloman/simren-issues/issues/203)

## v1.1.22 - 2025-04-03
- **FIX**: Show error message when deleting a resource fails (https://github.com/tiloman/simren-issues/issues/209)

## v1.1.21 - 2025-04-01
- **FIX**: Improve error handling for edit requests
- **FEATURE**: Show offtimes in resource calendar view (https://github.com/tiloman/simren-issues/issues/206)

## v1.1.20 - 2025-04-01
- **FEATURE**: File input field validates file format on client side
- **MAINTENANCE**: Automatic User deletion improvements

## v.1.1.19 - 2025-03-24
- **FIX**: New bookings with end date inside the timegap of the following booking could be created.
- **FIX**: Booking user was informed about new comments even for internal comments

## v.1.1.18 - 2025-03-17
- **MAINTENANCE**: Remove legacy comment model

## v.1.1.17 - 2025-03-16
- **FIX**: Tooltips were not displayed correctly (https://github.com/tiloman/simren-issues/issues/199)
- **FIX**: Add missing translation (https://github.com/tiloman/simren-issues/issues/194)
- **FIX**: fix redirect path after updating notifications
- **FIX**: New comment mail was not sent to the booking user. Added the option to opt-out new comment mails for users (https://github.com/tiloman/simren-issues/issues/198)
- **FIX**: Timetables only for rooms (https://github.com/tiloman/simren-issues/issues/197)
- **FEATURE**: Add type badge to resources (https://github.com/tiloman/simren-issues/issues/195)
- **FIX**: Consider configured mail server for sending invalid bookings mail (https://github.com/tiloman/simren-issues/issues/191)
- **FIX** : Sort resources by alphabet in timetable form (https://github.com/tiloman/simren-issues/issues/196)
- **FIX**: Improved response mode for login page (https://github.com/tiloman/simren-issues/issues/183)
- **FEATURE**: The booking details are now shown per default (https://github.com/tiloman/simren-issues/issues/179)

## v1.1.16 - 2025-02-26
- **FIX**: In some cases it was possible that multiple mails were sent after setting an item to inactive (https://github.com/tiloman/simren-issues/issues/173)

## v1.1.15 - 2025-02-25
- **FIX**: Fixed an issue where a user could not be destroyed due to associations with the new comment model
- **FIX**: Ensure the right subdomain in invitation mail and some other small issues for the invitation process

## v1.1.14 - 2025-02-23
- **FEATURE**: Complete refactoring of the comment model including the option to create internal comments (https://github.com/tiloman/simren-issues/issues/133).
- **FIX**: Sort accessories alphabetically in resources form

## v1.1.13 - 2025-02-20
- **FEATURE**: increase image resolution for ressources (max width from 1000px to 1400px)

## v1.1.12 - 2025-02-16
- **FIX**: If no user was selected in combination with anonymous bookings, the booking could not be submitted (https://github.com/tiloman/simren-issues/issues/167).
- **FIX**: Mailpreference form was not submittable
- **FEATURE**: Preselect enddate after selecting a startdate (https://github.com/tiloman/simren-issues/issues/145)
- **FEATURE**: Opt out for new group notification mail (https://github.com/tiloman/simren-issues/issues/157). Defaults to false

## v1.1.11 - 2025-02-08
- **FIX**: reset filter link for resources view (https://github.com/tiloman/simren-issues/issues/166)
- **FIX**: Team infos were displayed wrong after failed login (https://github.com/tiloman/simren-issues/issues/162)

## v1.1.10 - 2025-02-05
- **FIX**: Sort resources by name (https://github.com/tiloman/simren-issues/issues/165)
- **MAINTENANCE**: Code refactoring and preparations for upcoming update (Rails 6 -> Rails 7)
- **FEATURE**: Changed wording for welcome page (https://github.com/tiloman/simren-issues/issues/164)

## v1.1.9 - 2025-02-02
- **FIX**: Reset to_be_deleted status after successful login
- **FEATURE**: Add extra Filter for users who will be destroyed. Add info in edit user view.
- **FEATURE**: Finally perform user deletion after inactivity for a specific time (last login). This time can be set in team settings. Defaults to 5 years. https://github.com/tiloman/simren-issues/issues/120

## v1.1.8 - 2025-01-23
- **FEATURE**: Custom Footer. Admins can now add a custom footer. You can find it under 'Administration - Other'. It's possible to add links, a logo, and a title. Admins can preview the footer before activating it.
- **FIX**: Bookings where marked as invalid due to insufficient leadtime
- **FIX**: When overdue bookings were extended, previously deactivated items were not reactivated

## v1.1.7 - 2025-01-23
- **FEATURE**: Add Changelog view

## v1.1.6 - 2025-01-23
- **FIX**: Notifications were not deletable
- **FIX**: Translation for 'category' was missing and sort categories in resource filter by name

## v1.1.5 - 2025-01-23
- **FIX**: for invalid bookings it was not posible to make an extension request

## v1.1.4 - 2025-01-23
- **FIX**: After handing out booking items, the start date of the booking was updated to the current time. This led to invalid bookings when handing out during closing hours. The start date is now updated to the next available time.

## v1.1.3 - 2025-01-23
- **FIX**: Fixed a bug where the dashboard table has reset the start day after toggling the compact view or the names view.
- **FIX**: Fixed a bug where the main resource was not updated after changing the resources of a booking.
- **FEATURE**: Added the ability to duplicate bookings

## v1.1.2 - 2025-01-23
- **FIX**: Fixes a bug where some sections were not toggleable (resource view, booking view, etc.)
- **FIX**: Fixed a bug where the resource was not available for a booking in edit mode.
- **FIX**: Display more bookings in the resource calendar view.
- **FEATURE**: Disabled items are now displayed in the availability charts.
- **FEATURE**: When a booking is handed out before the start time, the start time is now automatically set to the current time (quarter hours).
- **FEATURE**: Invalid bookings are now displayed on the dashboard
  - invalid bookings are now displayed in a separate section on the dashboard with the corresponding error message.
  - the checkup is triggered automatically after updating bookings, time tables, business hours, offtimes and after disabling, deleting or enabling items
- **FEATURE**: When a booking is overdue, the corresponding item is now automatically disabled and reenabled after it has been returned. A log entry in the item view is created for this every time.

## v1.1.1 - 2025-01-23
- **FIX**: fixed a bug that incorrectly indicated that an item was unavailable when it was actually available.

## v1.1.0 - 2025-01-23
- **FIX**: Link to resource from booking did not work

## v1.0.9 - 2025-01-23
- **FEATURE**: Ability to switch the view between resources and usernames in the dashboard table.

## v1.0.8 - 2025-01-23
- **FIX**: deprecation warning from various dependencies
- **FEATURE**: Changelog
- **FEATURE**: Pagination for Booking view


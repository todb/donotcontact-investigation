# Notes

So, we get this email from `DoNotContact.net <optout@donotcontact.net>` with a subject of, `Daily Opt-Out Requests from DoNotContact.net (August 20, 2026)`.

It goes something like this:

> Users have submitted legally valid opt-out requests between *August 19,
2026, 08:00 AM EDT* and *August 20, 2026, 08:00 AM EDT*.

[\..some links...\]

> Under federal law (CAN-SPAM Act and TCPA), you are legally required to
honor these requests within *10 business days*. Non-compliance can result in penalties up to *$50,120 per email* and *$1,500 per text message*

----

So scary! But it's okay, it's just a scam. The plan appears to be to send scary legalese emails to campaigns and threatening fines unless they click a link. Classic.

## The link

![Click here screenshot](images/click-here-screenshot.png)

hxxps://links.donotcontact.net/c/eyJ0IjoiY2xpY2siLCJzIjoiY2FtcGFpZ25fb3B0b3V0X0MwMDkyOTcxMV9hMTNkNWFjZSIsInIiOiJDMDA5Mjk3MTEiLCJlIjoiY2FtcGFpZ25fb3B0b3V0IiwidSI6Ijc2MWEzZWIwZmZmMCIsInVybCI6Imh0dHBzOi8vN2k3aDZlamg1YnhzbWQzc3Z3ZXdtN3N5Z3Uwb2x4bnAubGFtYmRhLXVybC51cy1lYXN0LTEub24uYXdzP2s9WkdGcGJIa3RiM0IwYjNWMGN5OHlNREkyTURneU1DOXZjSFJ2ZFhSZk1qQXlOakE0TWpCZlF6QXdPVEk1TnpFeExtTnpkZyZlPTE3ODc3NDYzNzQmcz00YjU5MjMyOTA4NmZhMjUxMDVmNjBjNzgwN2QxMTcxZjIzYWJhOTk1NzRkYjgxNDMxM2FjYzYyMTlkN2JhYWQ2IiwidHMiOjE3ODcyMjc5NzR9kSIUxxlLdmihO_w-ynB3vQZpEIAOr2WEC6tk_ic_Vro

Clearly it's personalized. Let's take a look!

Cool. So it's a csv with a bunch of hashes. The email says you can

- Use their API
- Hash all your contact data yourself and then compare
- Ask for help

I'm sure the intent is to ask for help. To do that, you email or you go to the compliance portal, which is:

hxxps://links.donotcontact.net/c/eyJ0IjoiY2xpY2siLCJzIjoiY2FtcGFpZ25fb3B0b3V0X0MwMDkyOTcxMV9hMTNkNWFjZSIsInIiOiJDMDA5Mjk3MTEiLCJlIjoiY2FtcGFpZ25fb3B0b3V0IiwidSI6ImQxNmIwNmYxZDlhOCIsInVybCI6Imh0dHBzOi8vZG9ub3Rjb250YWN0Lm5ldC9jYW1wYWlnbnMvY29tcGxpYW5jZSIsInRzIjoxNzg3MjI3OTc0fdTPrqjO9OPkBepztlNJFJ5OSKm2q4y-1BkXAIRVqm0_

Another personalized link. Table that for now, because who is this, anyway?

# Ian Hines and Beag, Inc.

His website is at https://donotcontact.net. Looks AI-generated of course. At the bottom is:

> © 2026 Beag, Inc. All rights reserved.

The lure email also purports to be from Beag, Inc. So pretty confident that's the origin.

Beag, Inc. is a Maryland company, so look here: https://egov.maryland.gov/BusinessExpress/EntitySearch/Business

Here's the registration:

![Registration screenshot](images/registration-screenshot.png)

So who is IAN PATRICK HINES? To LinkedIn! 

https://www.linkedin.com/in/ianpatrickhines/

![Ian Patrick Hines LinkedIn screenshot](images/ian-patrick-hines-linkedin-screenshot.png)

Notably:

![NationBuilder experience screenshot](images/nationbuilder-experience-screenshot.png)

This is hilarious: https://nationbuilder.com/myths. Doth protest too much? So they're a Republican version of NGP VAN, got it.

Let's search Ian Hines on FEC.gov:

https://www.fec.gov/data/receipts/individual-contributions/?contributor_name=Hines%2C+Ian

![FEC history screenshot](images/fec-history-screenshot.png)

# Compliance

Back to the scam at hand. Going to the link lands you here:

![Compliance page screenshot](images/compliance-page-screenshot.png)

So it's a pitch for services. I'm starting to think this is a scam!

There's also the API docs, at:

hxxps://links.donotcontact.net/c/eyJ0IjoiY2xpY2siLCJzIjoiY2FtcGFpZ25fb3B0b3V0X0MwMDkyOTcxMV9hMTNkNWFjZSIsInIiOiJDMDA5Mjk3MTEiLCJlIjoiY2FtcGFpZ25fb3B0b3V0IiwidSI6IjA0YjExOWJhNDUwNSIsInVybCI6Imh0dHBzOi8vZG9ub3Rjb250YWN0Lm5ldC9hcGktZG9jcyIsInRzIjoxNzg3MjI3OTc0fcfTSYiJ7q4q0CR1vNAm3EubX0cS5JXoT78c2OKBXunZ

(Personalized, again)

Lands you here:

![API docs screenshot](images/api-docs-screenshot.png)

So, points for doing it right -- the goal is not to get contact info from campaigns, because the API docs say you have to hash everything first:

![Hashing docs screenshot](images/hashing-docs-screenshot.png)

# Baiting

Fine, so I have a list of four "contacts" that look like normal hashes. The guidance says to hash all my contacts and then see if any match. The API also requires hashing (surprising!). That all seems like a lot of effort that approximately zero people will ever do under threat.

So let's talk to the guy!

## Initial email

The "contact us" link is optout@donotcontact.net, which is a weird place to send people who legitimately want this service, but okay.

![Initial email screenshot](images/initial-email-screenshot.png)

# The mystery continues

Is this a scam? Who is the target? Is it an op by an adversary? Who can say? Stay tuned! 

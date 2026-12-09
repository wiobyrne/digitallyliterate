---
{"dg-publish":true,"dg-permalink":"promise-or-guarantee","permalink":"/promise-or-guarantee/","title":"Is It a Promise or a Guarantee?","metatags":{"description":"A company's promise not to look at your data can change with the company; a system built so it cannot look is a guarantee, with limits of its own.","og:title":"Is It a Promise or a Guarantee?","og:description":"A company's promise not to look at your data can change with the company; a system built so it cannot look is a guarantee, with limits of its own.","og:type":"article"},"contentClasses":"dl-note dl-evergreen","tags":["privacy","encryption","digital-literacy","topic/privacy-and-data","topic/security"],"dg-note-properties":{"title":"Is It a Promise or a Guarantee?","description":"A company's promise not to look at your data can change with the company; a system built so it cannot look is a guarantee, with limits of its own.","created":"2026-11-19","last_updated":"2026-12-09","categories":"Evergreen","owner":"human","state":"reader-ready","tags":["privacy","encryption","digital-literacy","topic/privacy-and-data","topic/security"],"connections":["[[03 CREATE/32 Digitally Literate/Explainers/Privacy by Design]]","[[03 CREATE/33 Newsletter/DL 451]]","[[03 CREATE/33 Newsletter/DL 459]]"]}}
---


# Is It a Promise or a Guarantee?

A privacy promise is a statement about what a company will do with your data. A technical guarantee is a limit on what the company can do. "We will never read your messages" is a promise. A system built so the company has no way to read them is a guarantee.

The common question is, "Does this company say it respects my privacy?" The more useful one is, "What would stop it from changing its mind?" The difference matters whenever a tool asks you to trust it with something personal: your messages, your photos, your health records, your DNA.

## Promises depend on the company staying the same

A privacy policy is only as durable as the company behind it. Policies get rewritten, companies are bought and sold, and courts can order data handed over. None of that requires anyone to act in bad faith.

The genetic testing company 23andMe is a clear case. After it went bankrupt in 2025, a court approved the sale of its assets, including the genetic data of more than 15 million customers. The buyer, a nonprofit led by one of the company's co-founders, pledged to improve the privacy policies, so customers were now relying on a promise from a new owner.

Ask: if this company were sold tomorrow, what would happen to what I gave it?

## Guarantees are built into the system

A guarantee works differently. End-to-end encryption scrambles a message on the sender's device and unscrambles it only on the recipient's, so the service in the middle never holds a readable copy. A court order cannot make a company produce what it does not have.

Signal, an encrypted messaging app, publishes the subpoenas it receives. When a U.S. grand jury demanded account information for 37 phone numbers, the most Signal could provide was when each account was created and when it last connected. Message content and contact lists are not on its servers.

Think of the difference between a postcard and a sealed letter. The mail carrier may promise not to read the postcard. The sealed letter doesn't depend on that promise.

Ask: if someone demanded my data from this company, what could it actually hand over?

## Guarantees have edges too

A guarantee covers something specific, not everything. Encryption usually protects what you say, but the service may still know who you talk to and when (metadata, the information about a message rather than its content). A guarantee also depends on how the whole system is built. An unencrypted backup of your messages, for example, sits outside the protection the app advertises.

A guarantee also rests on math, and math can fail. Encryption works because certain math problems are too hard to solve. In December 2026, reports said AI systems had found a serious weakness in one of the most common kinds. A guarantee can also be weakened on purpose. A U.S. government encryption standard approved in 2006 was withdrawn after leaked documents suggested the National Security Agency had built in a backdoor.

The sealed letter still depends on the envelope. If the glue fails, or the envelope maker built in a way to open it, the seal promises more than it delivers.

Ask: what exactly is protected, what isn't, and who has checked that the protection holds?

## Start close to home

Pick the app that holds your most personal information.

- Does it say it won't look, or that it can't?
- What happens to your data if the company is sold or shuts down?
- What does it still keep, such as contacts or timestamps, even if the content is protected?
- Is it up to date? When the math behind a guarantee breaks, the fix usually arrives as a software update.

## Limits and open questions

Guarantees are not always available or practical. Many useful services need to read data to work, such as search, spam filtering, or shared documents. In those cases, a strong promise backed by law and outside audits may be the best option. A guarantee is also only as good as how it was built, and most people cannot check that themselves.

Open questions:

- When a service has to read your data, what would make its promise trustworthy?
- Who should verify that a technical guarantee works as described, and what happens when the verifier has reasons not to?

## Newsletter connections

- [[03 CREATE/33 Newsletter/DL 451\|Looks Good on Paper]]: the protection written down is not always the one people live with.
- [[03 CREATE/33 Newsletter/DL 459\|What We Cannot See]]: AI found weaknesses in the math behind encryption, and a past encryption standard turned out to have a backdoor.

## Related ideas

- [[03 CREATE/32 Digitally Literate/Explainers/Privacy by Design\|Privacy by Design]]: why staying safe shouldn't depend on each person finding the right settings.

## Appears in

- [[03 CREATE/32 Digitally Literate/Guides/Privacy\|Privacy]]: the fourth stop, on what a privacy promise can and cannot protect.

## Further reading

- [The Digital Envelope: Why Signal Is Different](https://wiobyrne.com/signal-the-digital-envelope/): how end-to-end encryption works, and what Signal can and can't see.
- [Privacy vs. Security in 2026](https://wiobyrne.com/privacy-vs-security-in-2026/): why keeping data safe and keeping it private are different questions.
- [Everything you need to know about encryption but were afraid to ask](https://wiobyrne.com/encryption/): an earlier introduction to encryption and what we should expect from companies and governments.

## What changed

- 2026-11-19: First published.
- 2026-12-09: Added that a guarantee rests on math and standards that can fail, a question about updates, and a sharper open question about verification.

---

Spot something that needs correcting or updating, or have an example from your own community? Email me at [hello@wiobyrne.com](mailto:hello@wiobyrne.com).

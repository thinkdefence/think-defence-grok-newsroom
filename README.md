# think-defence-grok-newsroom
How Think Defence, a UK defence website, runs an automated newsroom and knowledge base on Grok Bot: daily briefings, a weekly digest, and bot-to-bot workflows.

A short public description of how [Think Defence](https://www.thinkdefence.co.uk/) is run with Grok Bot.

This repository describes the setup. It is not the working workspace, and it contains no credentials, tokens or private addresses.

## What this is

Think Defence is a UK defence website with a long-running Knowledge Base.

The site is written and edited with a small fleet of Grok Bots, each with a defined job. Work moves between them as files, not as long pasted chat. Publishing stays under the editor's control.

Think Defence is run under Source 360, a light-touch commercial entity.

## Building on work that was already there

The Knowledge Base reviews start from writing that already exists. The editor had already done much of the hard research and writing. Grok is used to check, source, complete and extend that work, not to replace it.

[Ajax – History](https://www.thinkdefence.co.uk/docs/ajax-history/) is the clearest example. The chronological history was already on the site, including a table of contents. The review kept that structure, corrected facts against official sources, added missing official material (including written answers and, later, the Simcock Review), and completed the house elements the article still needed: a Document Information change table, a Sources and Further Reading section, and an excerpt. The aim was to make it the best open-source reference on the programme; the editor believes it is now the most complete public record.

## How handoffs work

Bots share one computer but not chat memory. Work is handed from one bot to another through a shared handoff-folder skill, not a long pasted message. Each folder is named by date and a short slug, and holds:

- `BRIEF.md` — written by the bot (or person) handing the work over: goal, scope, rules, inputs, and what "done" looks like.
- `PROGRESS.md` — kept by the bot doing the work, so a job can be resumed from files rather than from chat history.

The receiving bot is pointed at the folder instead of being given a long pasted brief.

That is how the Knowledge Base review was closed on 1 December 2026. The review bot handed its instructions, content and skills to TD - Content, which now writes new Think Defence articles to the same house rules.

## Bot roles

- **Grok Bot** — the primary bot. It routes work, keeps the other bots aligned, and does not replace the specialist roles below.
- **TD - News** — daily Defence News, and the weekly site digest, *The Week in Defence*, published to the website.
- **KB Review Bot** — reviewed and expanded Think Defence Knowledge Base articles on the live site through the WordPress connector. That review project ended on 1 December 2026, and its working methods were handed to TD - Content.
- **TD - Content** — new Think Defence articles, written to the same house rules, after the handover from the Knowledge Base review.
- **Copy Humanizer** — an optional last pass on writing that matters (for example launch pages or new articles). It works on drafts only, and is kept out of the daily and weekly news runs.
- **Filler Tasks** — plans how spare weekly allowance is used before the Monday reset, on work that reduces the next week's load for Think Defence and other projects. It has a Monday routine about two hours before the reset, and does not touch the reserved news automations.
- **YouTube - Think Defence** — reserved for later video work; that is not in regular use yet.

## Ongoing learning and refinement

Lessons from each round are written into reusable skills, scripts and standing rules, so the next article or batch starts from what already works. Examples include:

- a Think Defence article-review skill, updated as lessons come in
- scripted checks for excerpt length, affiliate images and links
- a shared source cache, so a source fetched for one article can be reused
- a move to batch files, so a set of articles can be worked from a written list and a progress file rather than from chat history
- usage-priority rules that keep first claim on the weekly allowance for the daily Defence News posts, *The Week in Defence*, and scheduled news work on other projects

## Daily and weekly pipeline

1. **Daily Defence News.** TD - News researches the day's developments and drafts short briefings.
2. **Weekly Think Defence digest.** TD - News writes *The Week in Defence*, published on the website. Recent example: [The Week in Defence, 28 Nov – 4 Dec 2026](https://www.thinkdefence.co.uk/2026/12/week-in-defence-2026-w49/). The series is at [thinkdefence.co.uk/category/week-in-defence](https://www.thinkdefence.co.uk/category/week-in-defence/).
3. **Knowledge Base and new articles.** Review methods and new writing follow the same house rules: sourced claims, excerpts fit for search, working links, and affiliate links only where they belong. Examples of articles updated during the Knowledge Base review include [Dragonfire](https://www.thinkdefence.co.uk/docs/dragonfire-laser-weapon/) and [Martlet](https://www.thinkdefence.co.uk/docs/martlet-lightweight-multirole-missile/).
4. **Monday filler planning.** Filler Tasks plans how any spare weekly allowance is used before the reset, on work that lightens the following week, without putting the scheduled news posts at risk.

## Weekly news format

The weekly news format has been refined over the editions. It now includes SEO and AEO tuning, a table of contents, focus keywords, affiliate links, and a curated-books fallback when no obvious book title can be found for a story. The same format was then used on a second site.

The news bots also check claims against official sources such as Hansard, and flag inconsistencies with the record without judgement.

## Guardrails

- **Draft first.** New articles are left unpublished. The editor publishes. Bots do not email, post or go live unless that specific action has been asked for.
- **Nothing on the site is deleted.** Posts, documents, media, tags, categories and comments are left in place. Editing the text of an article, when that work has been requested, is allowed.
- **Usage is protected.** The daily Defence News posts, *The Week in Defence*, and scheduled news work on other projects keep first claim on the weekly allowance. Other work, including filler planning, is arranged around that reserve.
- **Live edits need a clear request.** Connector writes to WordPress are only made when the editor has asked for that change.

## Distribution and integrations

The bots publish to WordPress. Publer's RSS automation picks up the feed and shares each post to X and Facebook. The *Week in Defence* category feed is shared automatically, and the bot writes no social text for it, so that distribution costs no Grok usage. Grok is used for the thinking and writing; plain integrations handle the repetitive posting and scheduling. Publer also handles scheduling and recycling of image and video content.

## What's next

These are plans, not work already done. Today usage is limited, and other work is rationed to protect the scheduled news posts. With more headroom, the next steps would be:

- Resume Knowledge Base review across the whole Think Defence library. So far that work has been done in batches and held back to protect usage.
- Index the research library of OneDrive PDFs and OneNote notes, so the bots can draw on those sources. This was deferred because of cost.
- Video for Think Defence and other projects, on YouTube, Facebook, Instagram and TikTok.
- Build out content, a new X account, and social automation on other projects.
- A bot that spots trending defence stories and drafts X replies that point to the relevant Think Defence article. Drafts would be reviewed before posting.
- More new Think Defence articles.

## Links

- [Ajax – History](https://www.thinkdefence.co.uk/docs/ajax-history/)
- [Think Defence](https://www.thinkdefence.co.uk/)
- [The Week in Defence](https://www.thinkdefence.co.uk/category/week-in-defence/)
- [Think Defence on X](https://x.com/thinkdefence)

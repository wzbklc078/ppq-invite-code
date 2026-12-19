# ppq.ai invite code: what does it actually do, where do you enter it, and what does PayPerQ cost without one? (the 5% discount explained)

PayPerQ (PPQ.AI) has no text promo code. There is no coupon field anywhere in its app, and nothing like "PPQ20" floating around discount sites. The entire referral system runs on invite links: a URL like ppq.ai/invite/ followed by an eight-character code, and the code does its work the moment the link opens. What you actually get through one is **5% off open-source models on the PPQ API**, and that is the only discount written into the program. If you just want to chat in the web app, you do not need an account at all, let alone an invite code.

That last part is the thing most pages about PPQ get wrong, so here it is up front.

> **Quick take**
> If you plan to use PPQ anonymously in the browser and pay per prompt, an invite link barely changes anything: the web app has no registration requirement, and the 5% discount does not apply there. The code matters if you pull models through the PPQ API, especially open-source ones, in your own tools or coding assistants. For everyone else, the real draw is the pricing model itself: no subscription, roughly 2 cents per query.
> 👉 [start on PayPerQ with the invite discount applied](https://ppq.ai/invite/febae3ed)

## What the invite code actually gets you

The affiliate page spells out the deal precisely. People who arrive through your link get **5% off open-source models on the API**. That is it. Web app chats, image generation, video, closed models like GPT-5, Claude and Gemini: none of these carry the discount, and there is no one-time credit or sign-up bonus attached to the link either.

Two more details worth knowing before you click anything:

- **The discount only lives on the API.** "Open-source models" means models like DeepSeek or Mistral-style open weights served through PPQ's API endpoint. If your workflow is typing into the browser app, you will never touch the part of the system where the 5% applies.
- **Why every other blog post is pushing a link.** The person sharing the link earns 15% of referred users' web-app spending and 10% of their open-source API spending, described by PPQ as potentially unlimited. So links are everywhere, but the benefit to *you* is that single narrow 5%.

If you are an API user, that 5% compounds quietly on every request. If you are not, the honest answer is that the code is close to irrelevant to your bill, and the anonymous pay-per-use setup is the actual product.

👉 [open the API access with the open-source model discount active](https://ppq.ai/invite/febae3ed)

## What PPQ actually costs (there are no plans to compare)

PPQ does not sell subscription tiers, so there is no Basic-vs-Pro table to build. Everything is metered: you top up a credit balance and each request draws it down. Here is the full cost structure in one place:

| Cost item | Amount | Notes |
| --- | --- | --- |
| Minimum top-up | $0.10 | Via crypto or credit card (Stripe) |
| Average cost per query | ~$0.02 | Smaller prompts cost less, larger ones more |
| Average web app spend | ~$4/month | Official figure for typical users |
| Whisper desktop dictation | ~$2.50/month | Separate desktop app, uses your PPQ API key |
| Video generation (Seed Dance 2.5) | ~$1.27 starting, ~$2.72 default | Varies with clip length and resolution |
| Bitcoin Lightning top-up bonus | +5% | On top-ups of $5 or more |

Two footnotes on that table. First, per-model token pricing (shown as cost per million tokens, split input/output, on the pricing page) varies wildly between models, and a hover panel on each model gives the median cost before you send anything. Exact numbers belong on the pricing page rather than in this article, because they change as providers adjust rates. Second, note that the **5% Lightning bonus and the 5% invite discount are two different things**: one is a bonus on your deposit, the other is a discount on specific API usage. Some writeups merge them into a single "everything is 95% off" claim, which is wrong.

Also worth flagging: every request costs money, including test calls. The documentation for a third-party PPQ plugin puts it bluntly: "PPQ charges per request. Do not send a test call unless you mean to spend." If you wire PPQ into an agent or coding assistant, a misconfigured loop can drain your balance silently.

## Using PPQ without an account

You can fund and use PPQ without ever creating a login. The moment you land on the site you get a **credit ID**: save that string anywhere, and you can restore your balance on any device by entering it. That is the anonymous path, and it pairs with the payment options that PPQ is mostly known for: Bitcoin, Monero and Litecoin, plus ordinary cards if you prefer, and the site is reachable over Tor or VPN.

If you do want an account, the privacy ladder goes roughly like this:

1. **Passkey** on your local device — no email involved.
2. **Email signup** — works, and a throwaway address keeps it disposable.
3. **Sign in with Google or GitHub** — most convenient, and the most identifying.

For context on how this differs from the subscription giants: ChatGPT Plus and Claude Pro bill a flat monthly fee whether you use them daily or not, and they require an account tied to a payment identity. PPQ inverts both of those. Whether that suits you depends on usage: heavy daily users may find flat subscriptions cheaper at their volume, while light or irregular users are the ones PPQ's metered model is built for. The average PPQ user spending $4 a month is the target picture, not the power user running batch jobs.

## The privacy badges, decoded

Model selection in PPQ carries badges that most overviews mention but never explain. They matter for what happens to your prompts after you send them:

| Badge | Meaning |
| --- | --- |
| **Anon** | Requests are sent without account linkage, but the prompt content itself is not stripped; the model provider may retain prompt data |
| **ZDR** | Zero data retention — no prompt data is stored in any capacity |
| **E2EE / TEE** | End-to-end encryption inside a trusted execution environment: your prompt is encrypted on your device, processed in an enclave, and neither PPQ nor the model provider can read it |

The E2EE models are the strongest option and are grouped under a dedicated "private" section in the model picker, alongside a separate "uncensored models" section. PPQ's own blog has also introduced the TEE model lineup explicitly for this purpose. If privacy is why you are considering PPQ in the first place, filter by badge before you filter by price.

## FAQ

**Where do I enter an invite code?**
There is no input field. The code is the eight characters at the end of the invite URL, and attribution happens automatically when the link opens. Some landing pages briefly show "Processing your invite..." before dropping you into the normal flow.

**Is there a promo code I can stack on top?**
No. PPQ's promotions consist of the invite link discount and the Lightning top-up bonus, and they apply to different things. No text codes exist to stack.

**Do gifted links still work?**
Existing gifted links can still be redeemed, but creating new ones is temporarily unavailable as of now. Check the affiliates page for the current status.

**Is PPQ a subscription?**
No. There are no plans, no renewal dates, and no recurring charge. You top up as little as $0.10 and spend down the balance per prompt. Nothing renews automatically.

## Should you bother with the invite code?

A simple decision path:

- **Browser user, occasional prompts** → skip the code entirely; just top up 10 cents and try it. 👉 [try PayPerQ without signing up](https://ppq.ai/invite/febae3ed)
- **API user on open-source models** → come in through an invite link so the 5% applies from your first request. 👉 [start on PayPerQ with the API discount applied](https://ppq.ai/invite/febae3ed)
- **Heavy daily user on closed flagship models** → run the math first; a metered service may still beat your flat subscription, but there is no discount on those models either way.

Before you click, confirm two things: the current per-model prices on PPQ's pricing page (they shift with provider rates), and how you plan to restore your balance if you skip the account, because the credit ID is the only thing standing between an anonymous balance and losing it.

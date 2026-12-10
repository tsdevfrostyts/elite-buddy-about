# Personal link hub — design system

## Design direction
Editorial portfolio meets developer-tool clarity: a restrained two-column identity and link directory, generous whitespace, predictable navigation and a single lime accent.

## Brand and verified media
- Personal identity: [tsdevfrostyts](https://github.com/tsdevfrostyts), publicly connected GitHub profile. Display name: DevFrosty.
- Profile photo: verified GitHub account avatar at `https://avatars.githubusercontent.com/u/133980608?v=4`; intentionally referenced remotely until an approved local copy is provided.
- Wordmark: `tsdevfrostyts.`, simple typographic signature. The original TS monogram is a functional fallback and favicon, **not** a claimed official logo.
- Featured project: [Elite Buddy](https://elite-buddy.com/), no fabricated endorsements.
- Social account URLs other than GitHub are based on the user's stated handles and need owner verification.

## Tokens
- Background: #0b1116
- Text: #f1f7f3
- Subdued text: #a2b4b0
- Accent: #c5ff87
- Hairline borders: #2e4844
- Typography: Space Grotesk headings; DM Sans UI/body
- Geometry: 17–20px cards; 8px spacing steps; large typography with quiet hierarchy
- Motion: 200ms on hover, removed when prefers-reduced-motion is enabled

## Protected behavior
- Domain: https://about.elite-buddy.xyz/
- Language switch TR/EN stored in `localStorage('link-hub-language')`
- All links remain standard anchors, external links open safely
- No cookies, analytics, forms or payment collection
- Mobile: single-column, links >= 44px touch targets

## Site owner follow-up
- Verify provisional Instagram, TikTok, YouTube and X URLs.
- Confirm whether contact@elite-buddy.com should remain public or change to a personal contact email.

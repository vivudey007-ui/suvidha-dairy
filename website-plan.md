# Suvidha Dairy — Premium Website Plan

**Agency:** DEY Marketing
**Domain ideas:** suvidhadairy.in | suvidhamilk.in | suvidha.dairy
**Tech:** Next.js (recommended) or HTML/CSS for fast ship
**Hosting:** Netlify (free, fast CDN, easy deploy)
**Design system:** Royal Blue #1B4FA8 · White #FFFFFF · Gold #F0B429

---

## Website Purpose

1. **Brand credibility** — looks premium, matches packaging quality
2. **Product showcase** — all 10 products, searchable
3. **Online ordering** — WhatsApp-first (fastest to ship), form-based
4. **Dealer/distributor acquisition** — B2B expansion for client
5. **Ad landing page** — every Meta/Google ad lands here, Pixel fires

---

## Page Architecture

```
/ (Home)
/products (All Products)
/products/[slug] (Individual Product)
/order (Order / Subscribe)
/dealers (Become a Dealer)
/about (Brand Story)
```

---

## Section-by-Section Wireframe

---

### SECTION 1 — Hero (Above the fold)

```
┌─────────────────────────────────────────────────┐
│  [Suvidha Logo]                    [Nav: Products | Order | About] │
│                                                   │
│         Healthy bhi. Tasty bhi.                   │
│              Suvidha bhi.                         │
│                                                   │
│    [Row of all 10 product packs — hero visual]    │
│                                                   │
│   [Order on WhatsApp ↗]  [Explore Products →]     │
│                                                   │
│    "Ek brand, poori dairy ki suvidha"             │
└─────────────────────────────────────────────────┘
```

**Design notes:**
- Background: white or very light blue
- Hero image: all Suvidha products arranged together (professional shot)
- Tagline font: bold, blue, large
- Two CTAs: WhatsApp (green button) + Explore (blue outline button)
- Subtle animation: products fade in one by one

---

### SECTION 2 — Trust Bar (Social Proof Numbers)

```
┌───────────────────────────────────────────────────┐
│  Premium Quality ✓  |  Pure Cow Milk ✓  |  10+ Products ✓  |  Made in India 🇮🇳  │
└───────────────────────────────────────────────────┘
```

Scrolling marquee or static pill badges. Builds trust instantly.

---

### SECTION 3 — Product Grid

**Heading:** "Poori Family Ki Poori Dairy"

```
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│  [Pack]  │ │  [Pack]  │ │  [Pack]  │ │  [Pack]  │
│ Cow Milk │ │Full Cream│ │  Toned   │ │  Chhach  │
│          │ │  Milk    │ │  Milk    │ │          │
│ Order ↗  │ │ Order ↗  │ │ Order ↗  │ │ Order ↗  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘

┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│  [Pack]  │ │  [Pack]  │ │  [Pack]  │ │  [Pack]  │
│   Dahi   │ │  Lassi   │ │  Ghee    │ │  Paneer  │
│          │ │          │ │          │ │          │
│ Order ↗  │ │ Order ↗  │ │ Order ↗  │ │ Order ↗  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘

┌──────────┐ ┌──────────┐
│  [Pack]  │ │  [Pack]  │
│  GOOLZ   │ │  COOLZ   │
│Badam/Pista│ │  Mango   │
│ Order ↗  │ │ Order ↗  │
└──────────┘ └──────────┘
```

Each card: product image, name, short tagline (from brand doc), "Order on WhatsApp" link.

---

### SECTION 4 — Why Suvidha (4 Pillars)

```
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   🏆         │ │   🐄         │ │   📦         │ │   🚚         │
│  Premium     │ │  Pure Cow    │ │  Complete    │ │  Convenient  │
│  Quality     │ │  Sourced     │ │  Dairy Range │ │  Delivery    │
│              │ │              │ │              │ │              │
│ Every product│ │ Milk direct  │ │ 10+ products,│ │ Suvidha ka   │
│ badge-backed │ │ from farm    │ │ ek brand     │ │ matlab       │
│              │ │              │ │              │ │ convenience  │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
```

---

### SECTION 5 — Product Spotlight (3 Hero Products)

**Subheading:** "Family Favorites"

Three featured product cards with more detail:
1. **Cow Ghee** — "Sirf ek ingredient. Pure cow milk. Asli ghee ka asli taste."
2. **GOOLZ Flavored Milk** — "Ab bacche khud maangenge doodh. Badam, Pista, Mango."
3. **Fresh Paneer** — "Mulayam aur taza. Kabhi crumble nahi karta. 100% Natural."

Each card: large product image, headline, 2-line description, "Order Now → WhatsApp"

---

### SECTION 6 — Brand Story (The Name Section)

**Heading:** "Suvidha ka matlab kya hai?"

Short section — powerful copy block:

> "Suvidha (सुविधा) ka matlab hai — convenience. Ease. Ek aise brand ka sapna jo India ki every family ko poori dairy ki zaroorat ek jagah se de sake.  
>
> Doodh, dahi, ghee, paneer, chhach, lassi — sab ek naam se. Premium quality ke saath. Farm se seedha aapki rasoi tak.  
>
> Yahi hai Suvidha."

Background: light blue, centered text, logo visible.

---

### SECTION 7 — Subscription / Daily Delivery CTA

**Heading:** "Daily Milk Delivery — Subscribe Karo"

```
┌──────────────────────────────────────────────────────┐
│  Roz subah fresh Suvidha milk chahiye?                │
│  Subscribe karo — daily home delivery aapke area mein │
│                                                        │
│  Name: [____________]  Phone: [____________]           │
│  City: [____________]  Products: [____________]        │
│                                                        │
│  [Subscribe Now — WhatsApp Se →]                       │
└──────────────────────────────────────────────────────┘
```

Form submits → WhatsApp message pre-filled with their details. Simple, no backend needed initially.

---

### SECTION 8 — Dealer / Distributor Section

**Heading:** "Suvidha Ko Apne Shehar Mein Laana Chahte Hain?"

```
┌──────────────────────────────────────────────────────┐
│  Dealer bano. Distributor bano. Partner bano.         │
│  Suvidha expand kar raha hai — pan India.             │
│                                                        │
│  Name: [____________]  City: [____________]            │
│  Phone: [____________]  Business Type: [________]      │
│                                                        │
│  [Submit Inquiry]                                      │
└──────────────────────────────────────────────────────┘
```

This section = B2B lead gen for client. Can unlock 10x growth for them.

---

### SECTION 9 — Testimonials

**Heading:** "Log Kya Bol Rahe Hain"

3 testimonial cards. Start with placeholder "⭐⭐⭐⭐⭐ — Coming soon" style, or collect real ones from client's existing customers within Week 1.

---

### SECTION 10 — Footer

```
┌──────────────────────────────────────────────────────┐
│  [Suvidha Logo]                                       │
│  Healthy bhi. Tasty bhi. Suvidha bhi.                 │
│                                                        │
│  Products: Milk | Dahi | Ghee | Paneer | Kids Drinks  │
│                                                        │
│  [Instagram] [Facebook] [YouTube] [WhatsApp]          │
│                                                        │
│  📞 +91-XXXXXXXXXX  📧 hello@suvidhadairy.in          │
│                                                        │
│  © 2026 Suvidha Dairy. Made with ♥ in India.          │
│  Website by DEY Marketing (deymarketing.in)           │
└──────────────────────────────────────────────────────┘
```

**Floating Element (always visible):**
Green WhatsApp button, bottom-right corner: "Order on WhatsApp 💬"

---

## Technical Specifications

### Stack Recommendation
```
Framework:    Next.js 14 (App Router)
Styling:      Tailwind CSS
Animations:   Framer Motion (subtle, premium feel)
Forms:        React Hook Form → WhatsApp redirect
Hosting:      Netlify
Analytics:    Meta Pixel + Google Analytics 4
SEO:          next/head, sitemap, structured data
Images:       next/image (optimized, fast load)
```

### Alternative (faster to ship):
```
Plain HTML + CSS + vanilla JS
Hosted on Netlify (drag and drop)
Build time: 1-2 days vs 3-4 days for Next.js
```

### Performance Targets
- Lighthouse score: 90+
- Mobile load time: < 3 seconds
- Core Web Vitals: all green
- Mobile-first design (60%+ Indian traffic = mobile)

### SEO Keywords to Target
- "suvidha dairy"
- "fresh cow milk delivery [city]"
- "buy paneer online india"
- "pure cow ghee online"
- "flavored milk for kids india"
- "dairy products home delivery"

---

## Color & Design System

| Element | Value |
|---|---|
| Primary Blue | #1B4FA8 |
| Secondary Blue (lighter) | #2E6FD8 |
| Gold/Yellow | #F0B429 |
| White | #FFFFFF |
| Light background | #F4F8FF |
| Text (dark) | #1A1A2E |
| Text (medium) | #4A4A6A |
| WhatsApp Green | #25D366 |

**Typography:**
- Headings: Poppins Bold (matches modern packaging feel)
- Body: Inter or Nunito (clean, readable)
- Accent (product names): Pacifico or Dancing Script (matches Suvidha's cursive product naming)

---

## WhatsApp Integration (MVP Ordering)

No backend needed for Phase 1. Use WhatsApp Business links:

```
https://wa.me/91XXXXXXXXXX?text=Namaste! Main Suvidha se order karna chahta/chahti hoon.

Product: [Auto-filled from button clicked]
Name: 
Address: 
```

Each "Order" button on product card pre-fills product name. Customer completes the rest.
This is fastest path to first order.

---

## Build Timeline

| Day | Task |
|---|---|
| Day 1 | Setup Next.js/HTML, design system, Hero section |
| Day 2 | Product Grid, Why Suvidha, Product Spotlight |
| Day 3 | Brand Story, Subscription form, Dealer form |
| Day 4 | Footer, WhatsApp button, mobile responsiveness |
| Day 5 | Meta Pixel install, GA4 setup, SEO meta tags |
| Day 6 | Testing (mobile + desktop), performance check |
| Day 7 | Deploy to Netlify, connect domain, go live |

**Total: 1 week to launch.**

---

## Post-Launch Add-ons (Phase 2, Month 2+)

- Online payment (Razorpay) for direct ordering
- Subscription management (daily/weekly delivery signup)
- Product inventory / availability toggle
- Blog section for SEO ("benefits of cow ghee," "why cow milk is better")
- WhatsApp Business API integration for automated order confirmation

---

*Website plan created by DEY Marketing for Suvidha Dairy | 2026*

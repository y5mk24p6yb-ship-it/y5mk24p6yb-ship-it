# SeasonpickCo · by jenn

The official link page for **SeasonpickCo** — printable coloring books, travel keepsakes & quiet stories from Korea.

Live page: **https://y5mk24p6yb-ship-it.github.io/y5mk24p6yb-ship-it/seasonpickco/**

## What is here

| Path | Purpose |
| --- | --- |
| `index.html` | Single-page link hub (header, free printable, Etsy coloring books, YouTube & Pinterest, footer) |
| `styles.css` | Page styling — cream `#F9F2E0`, terracotta `#B4633F`, coastal blue `#3A6F8C`, charcoal `#2D2926` |
| `fonts.css` + `fonts/` | Self-hosted Google Fonts (Cormorant Garamond · EB Garamond · Great Vibes, latin subset, SIL OFL) |
| `images/` | Book cover thumbnails, free-page previews and the social share card (`og_card.jpg`) |
| `freebies/seoul-free-coloring-pages.pdf` | The free 4-page *Seoul Neighborhoods* coloring sample (A4, 7.3 MB) |
| `favicon.svg` | Monogram favicon |

No cookies, no analytics, no third-party scripts. Fonts are served from this repository.

## Updating links

All buttons and cards are plain `<a href="…">` elements in `index.html`:

- **Etsy shop** — the blue button in the *Coloring Books* section → `https://seasonpickco.etsy.com`
- **Coloring book cards** — each `.book` card links directly to its Etsy listing.
- **Free printable** — the terracotta button in the *Featured* card → `freebies/seoul-free-coloring-pages.pdf`
- **Follow & Quiet Stories** — YouTube (`@your_luckycharm`, `@midnightconfession_lifegoeson`) and Pinterest (`your_luckycharms`)

## Switching on more books (Busan · Amazon KDP)

`index.html` already contains a ready-to-use template inside an HTML comment at the end of the
`Coloring Books` section. To publish a new card:

1. Add the cover as `images/cover_<name>.jpg` (480 × 679 px, under ~120 KB).
2. Copy the `<a class="book">…</a>` card from the comment into `<div class="books">` and fill in
   the title, description and listing URL.

For a **Busan by the Sea** book, the card is already drafted; for the **Amazon KDP paperback &
Kindle** block, the comment includes a complete `<div class="section-head">` with an *Also on
Amazon* heading and button. Remove the comment markers around the block you want and paste the
real URL.

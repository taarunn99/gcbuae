<p align="center"><img src=".github/banner.svg" alt="gcbuae.com. A 250+ page surfaces catalogue." width="100%"/></p>

<p align="center">
  <a href="https://gcbuae.com"><img src="https://img.shields.io/badge/Live-gcbuae.com-c8a46a?style=for-the-badge" alt="Live site"/></a>
  <a href="https://tarunshukla.com/work/gcbuae-catalogue"><img src="https://img.shields.io/badge/Case_study-tarunshukla.com-0b2147?style=for-the-badge" alt="Case study"/></a>
  <img src="https://img.shields.io/badge/Lighthouse-100%20%2F%2098%20%2F%20100%20%2F%20100-2ea043?style=for-the-badge" alt="Lighthouse 100 98 100 100"/>
</p>

# gcbuae.com

The catalogue website of Global Classic Building Materials in the UAE, for the brands it sells: KalingaStone, Jaquar and FILA. Built from scratch.

## The challenge

The product range lived only in printed PDF catalogues: 128 KalingaStone swatches, 1,387 Jaquar product images and 34 FILA products. Buyers and architects search by shade and product name, and increasingly they ask ChatGPT and Google's AI answers instead of scrolling results.

## What we built

- **250+ pages** from the catalogues: KalingaStone shades, the Jaquar range, about 45 FILA products and 44 blog posts.
- **One source of truth per product line:** a verbatim extraction of the printed catalogue. Brand spellings are kept exactly, never "corrected".
- **Three passes per line:** content and SEO first, then a creative pass that turns tables into designed interactive sections, then performance.
- Structured data and clean URLs on every page, so search engines and AI answers can read the catalogue.

## Results

| | |
|---|---|
| Lighthouse | **100 / 98 / 100 / 100** |
| ChatGPT and Google AI Overviews | **#1 for every brand it sells** |
| Google AI Mode | **#1** for KalingaStone and FILA Surface Solutions, **#3** for Jaquar |
| Google UAE | **#1** for "global classic building materials" and "fila uae supplier" |

## Stack

| Concern | Choice |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack) |
| Language | TypeScript, React 19 |
| Styling | Tailwind CSS v4 |
| Animation | GSAP 3, Motion, Lenis on the GSAP ticker, OGL for WebGL |

## Run it

```bash
npm install
cp .env.example .env.local
npm run dev
```

| Script | Does |
|---|---|
| `npm run dev` | Dev server (Turbopack) |
| `npm run build` | Production build |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint |

How a product line gets built: [PILLAR-PLAYBOOK.md](PILLAR-PLAYBOOK.md). Built by [Tarun Shukla](https://tarunshukla.com).

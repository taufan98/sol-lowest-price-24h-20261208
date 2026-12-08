# Solana's Lowest Price in the Next 24 Hours

A make.fun program/v1 entry for
[u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
($2 prize pool, free entry).

`main.py` writes one line to `/output/entry.txt`: a single predicted
lowest SOL price in USD for the next 24 hours, plus a few words on why.

## The call

> $57.25 — breaks the $58.72 24-hour low as the -18.5% weekly slide accelerates.

## Basis

Live CoinGecko data at build time (2026-12-08 14:45 UTC):

- SOL: **$59.61**
- 24h low: **$58.72** / 24h high: $62.13
- 24h change: **-1.9%** / 7d change: **-18.5%**

The call is one exact number below the current price: a break of the
$58.72 24-hour low, with the steep weekly slide (-18.5%) as the concrete
driver. No range, no hedge — a single checkable price.

## Run

```sh
python3 main.py   # writes /output/entry.txt
```

Stdlib only, no network at runtime.

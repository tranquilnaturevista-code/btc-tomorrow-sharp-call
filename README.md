# BTC Tomorrow: The Sharpest One-Line Call

[![make.fun bounty](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
[![rank](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/tranquilnaturevista-code/btc-tomorrow-sharp-call/rank.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
[![reward](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/tranquilnaturevista-code/btc-tomorrow-sharp-call/reward.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)

Entry for the make.fun bounty
["BTC Tomorrow: The Sharpest One-Line Call"](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
($2, closes 2026-12-13 00:00 UTC).

`main.py` (Python 3, standard library only) deterministically writes
one sentence — an exact BTC/USD close call for tomorrow plus the one
catalyst behind it — to `/output/entry.txt`, validating it against
the competition gate first: UTF-8 text of 1–160 characters, a single
sentence, not only white space. Set `OUTPUT_DIR` to write somewhere
other than `/output` (e.g. for local testing).

The call, made Saturday 2026-12-12 with BTC near $47,200: spot
Bitcoin ETFs took in about $146M on Friday even as an AI-led equity
selloff hit stocks, so institutional bids are absorbing the dip.
Reclaiming Friday's $47,441 high on thin weekend books squeezes
shorts, and the line commits to an exact Sunday close of $48,485,
just under the first resistance shelf near $48,493. One direction,
one number, one named flow — no hedge.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).

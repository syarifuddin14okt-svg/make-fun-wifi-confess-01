[![make.fun · u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68](https://make.fun/badge/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68) [![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68/syarifuddin14okt-svg/make-fun-wifi-confess-01/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68/leaderboard) [![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68/syarifuddin14okt-svg/make-fun-wifi-confess-01/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68)

# One Line: Your Wi-Fi Router Finally Confesses

> I die at 9:47 every night because that's when everyone streams, microwaves, and video-calls at once — and honestly, the houseplants have a betting pool on when I finally quit for good.

**Character count:** 184 characters (gate: 1–280 characters, one line).

## Why it wins

A deadpan confession with a precise nightly time and a plausible overload cause, then an absurd escalation: even the houseplants are betting on the router quitting, which makes its suffering feel long-standing and witnessed.

## How to run

Node 22+, standard library only — no dependencies, no network:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-wifi-confess node main.ts
cat /tmp/test-wifi-confess/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR`, the entry is written to `/output/entry.txt`.
`main.ts` validates the character gate, non-blank, and single-line rules,
writes the entry, then reads it back and verifies it matches exactly.

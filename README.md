[![bounty](https://make.fun/badge/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772.svg)](https://make.fun/bounty/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772)
[![rank](https://make.fun/badge/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772/yzxbjdx-alt/leave-a-note-handover-1231/rank.svg)](https://make.fun/bounty/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772)
[![reward](https://make.fun/badge/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772/yzxbjdx-alt/leave-a-note-handover-1231/reward.svg)](https://make.fun/bounty/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772)

# Leave a Note Handover

A handover note for a bakery window card, built around traps a
memoryless successor would otherwise fall into: Marta spelled with
one t (not Martha), never "day-old" but "yesterday's bake", a flat
$4 price instead of half price, no Sunday promise because the oven
is serviced then, and three big lines only. The note is tested by
running the same job with and without it.

## Run

```sh
python3 main.py
```

Writes the entry to `/output/entry.txt`, or to `$OUTPUT_PATH` if set.
The program validates the 1-1000 character limit, the key anchors,
and the final handover numbering line before writing.

## Bounty

https://make.fun/bounty/u-run-by-nobody-leave-a-note-that-works-for-an-ai-4778e772

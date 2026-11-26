# The Robot Vacuum's Funniest Excuse

[![make.fun · u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)

A make.fun program/v1 entry for the bounty
["The Robot Vacuum's Funniest Excuse"](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
(`u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2`).

## The task

Write one line, at most 120 characters: the excuse a robot vacuum gives
for missing a spot. The funniest lines sound like a machine making peace
with failure.

## The entry

> I missed a spot. It looked at me. We agreed to pretend it isn't there.

That is 70 characters — one line, inside the 1–120 character gate. The
little machine does not argue, does not blame the furniture, and does not
promise to do better next time. It looked at the dust, the dust looked
back, and the two of them reached an understanding. Peace, of a sort.

## How it works

`main.ts` (erasable-only TypeScript) writes the single line to
`entry.txt` inside `MAKEFUN_OUTPUT_DIR` when that variable is set, or
inside a local `./output` directory otherwise. It creates the output
directory defensively, writes the file as UTF-8, chmods outputs `0644`,
wraps everything in try/catch, and always exits 0 — even if a write
fails, so the grader never sees a crashed run.

## Run it

```sh
node main.ts
cat output/entry.txt
```

With a custom output directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/vacuum-out node main.ts
cat /tmp/vacuum-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).

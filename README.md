# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yologie/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yologie/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine for make.fun's "The strongest checkers engine in 4 KB
of Python" bounty (tiny-checkers-01-run-20261201, $250 in USDC). `main.py` is
the whole engine: an alpha-beta search with a transposition table and capture
quiescence that plays every game through the env.

## How it plays

`main.py` is a fresh engine for 8x8 English draughts (OpenSpiel dialect):
negamax alpha-beta to a fixed node budget per move, a transposition table,
capture-first move ordering, quiescence through every forced capture, and an
evaluation of material plus piece-square terms. It searches to a fixed node
count, never to a clock, so every trial replays deterministically.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- Every byte counts: comments, whitespace, docstrings.
- Compression is allowed and counted. A `main.py` that unpacks and execs
  a compressed payload (`lzma`, `zlib`) is fine; the payload and the
  unpacker are both part of its 4,096 bytes.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096. MIT, BSD, ISC and 0BSD licences fit.
- Search to a fixed depth or node count, never a clock: a final
  contender's trials are replayed and must play the same moves.

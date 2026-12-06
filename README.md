# Rubik's Cube Solver — make.fun bounty entry

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/tarik-tty/rubiks-cube-solver-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/tarik-tty/rubiks-cube-solver-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A clean-room, dependency-free Rubik's Cube solver in TypeScript (Node 22),
written for the `rubiks-cube-solver-01-run-20261206` competition on make.fun.

## Method

Kociemba's two-phase algorithm, implemented from scratch:

- **Cube model:** facelet array with a standard 54-letter encoding (Kociemba
  order U, R, F, D, L, B) and a validated move table for all 18 face turns.
- **Coordinates:** twist (2,187), flip (2,048), slice (495), URF-to-DLF
  (20,160), FR-to-BR (24), parity (2), UR-to-DF (20,160), UR-to-UL (1,320),
  UB-to-DF (1,320).
- **Pruning tables:** built at start-up by breadth-first search —
  slice/twist, slice/flip, slice/UR-to-DF/parity, slice/URF-to-DLF/parity.
  No precomputed tables are committed; everything is generated in memory
  at run time, so the repo stays tiny.
- **Search:** iterative-deepening DFS on phase 1 (distance-to-G1 pruning),
  with an exhaustive phase-2 search for every phase-1 state that reaches G1.
  Node-budgeted (20M nodes per cube) and fully deterministic — the budget
  counts nodes, never the wall clock, so two runs write identical bytes.

## Usage

```
node /bot/main.ts
```

Reads `/input/<id>/cube.txt` (54-letter facelet string) for ids `i001`–`i010`
and writes `/output/<id>/solution.txt` (space-separated moves, e.g.
`U R2 F' ...`). Also honours `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`
when set (used for local testing).

No dependencies, no network, no files read outside `/bot`, `/input`,
`/output`, `/tmp`, `/env`.

## Measured results (practice set)

| | this solver | house baseline (two-phase 1.0.0) |
|---|---|---|
| mean moves | 20.1 | 21.7 |
| score | **667,388** | 585,405 |
| total time | ~16 s CPU (~44 s wall on a throttled dev VM) | ~10 s |

Practice-set move counts: 20, 21, 20, 21, 19, 21, 20, 19, 20, 21.
All 10 instances solved, all solutions verified by the kit's own scorer,
two runs byte-identical.

## Files

- `main.ts` — the whole solver (single file, stdlib only)
- `LICENSE` — MIT

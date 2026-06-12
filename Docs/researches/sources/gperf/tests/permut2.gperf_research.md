# Research: sources/gperf/tests/permut2.gperf

## Purpose

This file is a gperf input corpus for a two-character permutation stress case. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 4 non-empty key entries become the generated lookup set. The four entries are chosen to force gperf to reason about near-permutation inputs rather than normal language keywords.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-test` feeds it to `gperf -m5` and compares the generated code against `permut2.exp`.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-test` feeds it to `gperf -m5` and compares the generated code against `permut2.exp`.

## Risks

Its tiny size means almost every character change alters the intended collision and permutation scenario.

## Test/build signals

The regression signal is `permut2.out` under `make check-test`.

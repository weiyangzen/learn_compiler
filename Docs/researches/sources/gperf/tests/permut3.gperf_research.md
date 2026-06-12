# Research: sources/gperf/tests/permut3.gperf

## Purpose

This file is a gperf input corpus for a three-letter permutation stress case. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 4 non-empty key entries become the generated lookup set. Like `permut2.gperf`, the value is in the arrangement of close permutations, not in any external token schema.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-test` runs `gperf -m5` on the file and diffs the result against `permut3.exp`.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-test` runs `gperf -m5` on the file and diffs the result against `permut3.exp`.

## Risks

The corpus is too small to hide behavior changes, so modifications immediately shift the hash search space and expected output.

## Test/build signals

Its direct signal is `permut3.out` versus `permut3.exp`.

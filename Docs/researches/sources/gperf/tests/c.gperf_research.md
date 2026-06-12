# Research: sources/gperf/tests/c.gperf

## Purpose

This file is a gperf input corpus for ANSI C reserved words. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 32 non-empty key entries become the generated lookup set. Its flat key list is deliberately small and conventional, making it the baseline corpus for the default C-oriented test path.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-c` generates `cinset.c` from this file and validates positive membership with `test.c`; `check-test` also reuses the same text as a negative/partial-overlap smoke input against the Ada table built earlier.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-c` generates `cinset.c` from this file and validates positive membership with `test.c`; `check-test` also reuses the same text as a negative/partial-overlap smoke input against the Ada table built earlier.

## Risks

The file pulls double duty as both a positive and mixed-membership corpus, so edits can break more than one expectation at once.

## Test/build signals

The main regression artifact is `c.out` versus `c.exp`, with additional behavior covered by `test-7.out` versus `test-7.exp`.

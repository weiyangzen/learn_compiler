# Research: sources/gperf/tests/pascal.gperf

## Purpose

This file is a gperf input corpus for Pascal reserved words. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 36 non-empty key entries become the generated lookup set. The file is intentionally just a word list, keeping the test focused on lookup behavior instead of struct-field generation.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-pascal` invokes `gperf -o -S2 -I` on the file, compiles the result with `test.c`, and checks that each word resolves.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-pascal` invokes `gperf -o -S2 -I` on the file, compiles the result with `test.c`, and checks that each word resolves.

## Risks

This path depends on gperf's optimized switch/table output staying stable enough for the expected transcript.

## Test/build signals

The target produces `pascal.out` and compares it to `pascal.exp`.

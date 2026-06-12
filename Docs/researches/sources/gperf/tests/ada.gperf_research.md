# Research: sources/gperf/tests/ada.gperf

## Purpose

This file is a gperf input corpus for Ada reserved words. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 63 non-empty key entries become the generated lookup set. The payload is a flat key list, so the effective API is the generated `in_word_set` function rather than any hand-written structure.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-ada` runs `gperf -k1,4,'$' -I` on it, compiles the generated table with `test.c`, and verifies that every input line is accepted.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-ada` runs `gperf -k1,4,'$' -I` on it, compiles the generated table with `test.c`, and verifies that every input line is accepted.

## Risks

The test depends on the chosen key positions and Ada spelling set remaining aligned with the expected output.

## Test/build signals

Its concrete build signal is `ada-res.out` compared with `ada-res.exp` during `make check-ada`.

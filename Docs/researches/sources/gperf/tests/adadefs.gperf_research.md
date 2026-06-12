# Research: sources/gperf/tests/adadefs.gperf

## Purpose

This file is a gperf input corpus for Ada predefined identifiers. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 54 non-empty key entries become the generated lookup set. It is another key-only fixture, but it exercises a different gperf mode by enabling duplicate handling and a larger table size factor.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-ada` also runs `gperf -D -k1,'$' -s 2 -I` on this file and validates lookups with the same `test.c` harness.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-ada` also runs `gperf -D -k1,'$' -s 2 -I` on this file and validates lookups with the same `test.c` harness.

## Risks

Because it models predefined words instead of reserved syntax, token drift here can silently broaden or narrow the accepted language surface.

## Test/build signals

The file contributes `ada-pred.out` versus `ada-pred.exp` in `make check-ada`.

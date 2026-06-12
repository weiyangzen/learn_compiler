# Research: sources/gperf/tests/modula3.gperf

## Purpose

This file is a gperf input corpus for Modula-3 reserved words in both uppercase and lowercase spellings. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 106 non-empty key entries become the generated lookup set. The duplicated casing is the important data feature here: the key set is not just language vocabulary, it is also a case-sensitivity probe.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-modula3` runs `gperf -k1,2,'$' -I` on it, compiles the generated table with `test.c`, and verifies all entries are found.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-modula3` runs `gperf -k1,2,'$' -I` on it, compiles the generated table with `test.c`, and verifies all entries are found.

## Risks

The duplicate semantic vocabulary in two casings makes the fixture sensitive to case-handling regressions and duplicate-key policy changes.

## Test/build signals

Its explicit signal is `modula.out` diffed against `modula.exp` during `make check-modula3`.

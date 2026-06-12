# Research: sources/gperf/tests/modula2.gperf

## Purpose

This file is a gperf input corpus for Modula-2 reserved words. It is intentionally lightweight so the tests exercise lookup-table generation on a compact, readable key set.

## Important APIs/data structures

The important data structure is implicit rather than explicit: 40 non-empty key entries become the generated lookup set. The file is a bare keyword list, emphasizing option-driven codegen behavior rather than payload complexity.

## Control flow

The file itself has no runtime code. Its control flow is entirely driven by external recipes that feed the keys to gperf and then either compile the generated lookup or compare emitted source text. `check-test` uses it as a demonstration input via `gperf -n -k1-8 -l` and diffs the emitted source against `modula2.exp`.

## Dependencies

The file depends on gperf input syntax and on whichever harness or expected output the surrounding make target uses. Because there is no hand-written struct in the file, the generated API shape is controlled entirely by the invoking gperf options.

## Integration points

`check-test` uses it as a demonstration input via `gperf -n -k1-8 -l` and diffs the emitted source against `modula2.exp`.

## Risks

This fixture exists to stabilize code generation text, so even harmless formatting changes in gperf can invalidate the expected output.

## Test/build signals

The reportable signal is `modula2.out` compared with `modula2.exp` under `make check-test`.

# Research: sources/gperf/tests/incomplete.gperf

## Purpose

This fixture checks that gperf can cope with user-provided incomplete type declarations while generating a record table. It uses month data as a compact, readable payload.

## Important APIs/data structures

The important declaration is the forward declaration `struct month;` before the `%%` section. The entries then provide key plus numeric payload columns without spelling out the full struct definition in the fixture.

## Control flow

There is no inline code. `Makefile.in` runs `gperf -t` on the file during `check-test`, captures the emitted C source, and diffs it against `incomplete.exp`.

## Dependencies

The test depends on gperf's `%struct-type`-style parsing behavior for typed tables and on the expected-output file that captures the historical emitter result.

## Integration points

It covers a niche generator feature that the simpler word-list fixtures cannot reach: preserving incomplete declarations around generated lookup tables.

## Risks

Because the fixture is intentionally incomplete, it is easy for future readers to mistake it for malformed data rather than a deliberate generator edge case.

## Test/build signals

The explicit signal is `incomplete.out` versus `incomplete.exp` inside `make check-test`.

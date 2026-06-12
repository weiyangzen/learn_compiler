# Research: sources/gperf/tests/lang-ucs2.gperf

## Purpose

This file is a binary-key lookup fixture for language names encoded as UCS-2 byte pairs. It verifies that gperf-generated lookup tables can handle embedded NUL bytes and non-ASCII payloads.

## Important APIs/data structures

The declared type is `struct language { const char *foreign_name; const char *english_name; const char *locale; };`. The keys are byte string literals rather than plain text identifiers, and the generated lookup is requested with `-K foreign_name`.

## Control flow

`Makefile.in` drives it through `gperf -k4 -t -l -I -K foreign_name`, compiles the output with `test2.c`, then feeds binary test input from `lang-ucs2.in` into the resulting executable.

## Dependencies

Dependencies include gperf, the binary-aware `test2.c` harness, and the external expected transcript `lang-ucs2.exp`.

## Integration points

It is the binary-key companion to `lang-utf8.gperf`, covering a generator edge case that ordinary line-based text fixtures cannot reach.

## Risks

The file is difficult to inspect manually because the semantic key is encoded as byte escapes. Any tooling that normalizes escapes or text encoding can corrupt the test silently.

## Test/build signals

The explicit signal is `lang-ucs2.out` versus `lang-ucs2.exp` during `make check-lang-ucs2`.

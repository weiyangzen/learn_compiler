# Research: sources/gperf/tests/chill.gperf

## Purpose

This file captures a large CHILL language keyword and directive table for code-generation regression tests. It exercises duplicated uppercase/lowercase forms, semantic flags, and token metadata in one fixture.

## Important APIs/data structures

The key structure is `struct resword` with fields `name`, `token`, `rid`, and an inline `enum toktype { RESERVED, DIRECTIVE, PREDEF } flags;`. It also references an external `tree ridpointers[]`, signalling that the generated code is intended to plug into a compiler front end.

## Control flow

The file contains only the data declaration and entries. `Makefile.in` feeds it to gperf with `-L C -F ', 0, 0, 0' -D -E -S1 -j1 -i 1 -g -o -t -k'*'`, then compares the normalized output against `chill.exp`.

## Dependencies

Dependencies include gperf's support for struct-valued records, the external token and `rid` enums referenced in the entries, and the `check-test` target.

## Integration points

Within this subset it is the richest compiler-keyword fixture, covering reserved words, directives, predefined identifiers, and case duplication in a single file.

## Risks

The table is dense and repetitive, which makes accidental copy/paste drift likely. Because the expected output is diff-based, even benign gperf emitter changes can force a large review surface.

## Test/build signals

The active signal is `chill.out` matching `chill.exp` under `make check-test`.

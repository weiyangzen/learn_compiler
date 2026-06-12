# Research: sources/gperf/tests/cplusplus.gperf

## Purpose

This file describes a GNU C++ parser keyword table with both standard and extension spellings. It is used as a code-generation demo for parser-facing perfect hashes, not just membership testing.

## Important APIs/data structures

The declared payload is `struct resword { const char *name; short token; enum rid rid;};`. Entries include alternative operator words like `and_eq`, compiler extensions such as `__signature__`, and punctuation token codes like `'!'` or `'^'` stored alongside parser token identifiers.

## Control flow

The file is consumed by `Makefile.in` through `gperf -L C -F ', 0, 0' -j1 -g -o -t -N is_reserved_word -k1,4,7,'$'`. The resulting code is normalized and compared against `cplusplus.exp` during `check-test`.

## Dependencies

It depends on external token enums, `enum rid`, and gperf's ability to emit string tables and lookup code that preserve the intended parser constants.

## Integration points

This is the C++ counterpart to `c-parse.gperf` and `objc.gperf`, giving the test suite coverage over another front-end keyword surface.

## Risks

The mix of extensions, alternative operators, and punctuation-backed tokens makes the file easy to desynchronize from any consumer parser contract. It also encodes assumptions about keyword casing and extension availability.

## Test/build signals

The direct regression signal is `cplusplus.out` versus `cplusplus.exp` in `make check-test`.

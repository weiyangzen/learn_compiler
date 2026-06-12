# Research: sources/gperf/tests/gpc.gperf

## Purpose

This file models ISO Pascal reserved words for the GNU Pascal compiler example path. It verifies that gperf can emit a keyword recognizer carrying both token IDs and a language-class tag.

## Important APIs/data structures

The hand-written type is `struct resword { char *name; short token; short iclass;};`. Every row maps a Pascal keyword to a token and the `PASCAL_ISO` class marker expected by the generated recognizer.

## Control flow

The file has no runtime section. `Makefile.in` invokes `gperf -g -o -j1 -t -N is_reserved_word` on it and diffs the post-processed emitted source against `gpc.exp`.

## Dependencies

It depends on gperf syntax plus external token and `PASCAL_ISO` constants that are not declared inside this file.

## Integration points

This is one of the parser-demo fixtures in `check-test`, complementing the more complex C-family examples with a simpler Pascal schema.

## Risks

Because the payload uses mutable `char *name` rather than `const char *`, consumers may encode specific code-generation expectations. Token/class constant drift is the main semantic risk.

## Test/build signals

The active signal is `gpc.out` matching `gpc.exp` in `make check-test`.

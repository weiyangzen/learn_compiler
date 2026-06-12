# Research: sources/gperf/tests/c-parse.gperf

## Purpose

This file models the keyword table used by a GNU C and Objective-C parser demo. It exists to verify that gperf can emit a parser-ready lookup function with mixed language extensions, token IDs, and `enum rid` metadata.

## Important APIs/data structures

The important hand-written structure is `struct resword { const char *name; short token; enum rid rid; };`. The dataset mixes Objective-C `@` keywords, GNU underscored extensions, and standard C storage/type/control tokens, all designed for generation of `is_reserved_word`.

## Control flow

There is no runtime body in the file itself; control flow is external. `Makefile.in` pipes the fixture through gperf with `-L KR-C -F ', 0, 0' -j1 -i 1 -g -o -t -N is_reserved_word -k1,3,'$'`, normalizes the emitted source text, and diffs it against `c-parse.exp`.

## Dependencies

The file depends on gperf syntax, the external `enum rid` and token constants expected by the generated code, and the `check-test` recipe in `Makefile.in`.

## Integration points

Its integration point is the parser-oriented regression path in `check-test`; it is one of the canonical examples that documents how parser tables embed semantic metadata instead of plain strings.

## Risks

The token names and `rid` enum tags are external contracts. If parser enums or extension spellings diverge, the generated code can stay syntactically valid while becoming semantically wrong.

## Test/build signals

The subset exposes one explicit signal: `check-test` must reproduce `c-parse.exp` exactly after post-processing line endings and embedded source paths.

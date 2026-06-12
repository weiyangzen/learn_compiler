# Research: sources/gperf/tests/java.gperf

## Purpose

This file defines a GNU Java compiler keyword table. It is a parser-facing example with token constants rather than a plain membership set.

## Important APIs/data structures

The file declares `struct java_keyword { const char *name; int token; };` and maps each Java reserved word to a `*_TK` token. The comments tie the fixture to the historical GNU Java front end.

## Control flow

Its content is transformed by `Makefile.in` via `gperf -L C -F ', 0' -t -j1 -i 1 -g -o -N java_keyword -k1,3,'$'`, then normalized and compared with `java.exp`.

## Dependencies

The generated code depends on gperf plus external token constants such as `ABSTRACT_TK`, `DEFAULT_TK`, and peers.

## Integration points

It is one of the language-keyword demo inputs in `check-test`, covering a non-C-family front-end schema.

## Risks

The fixture is historically frozen to a specific Java keyword set and token naming scheme; updating it without the corresponding consumer context would be easy to get wrong.

## Test/build signals

The operative signal is `java.out` matching `java.exp` during `make check-test`.

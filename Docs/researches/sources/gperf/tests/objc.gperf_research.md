# Research: sources/gperf/tests/objc.gperf

## Purpose

This file is the Objective-C parser keyword example in the gperf test suite. It focuses on ObjC `@` forms plus C-family keywords and GNU extensions.

## Important APIs/data structures

It declares `struct resword { char *name; short token; enum rid rid; };` and binds Objective-C and C-family spellings to parser token and `rid` metadata.

## Control flow

`Makefile.in` feeds it to gperf with `-j1 -i 1 -g -o -t -N is_reserved_word -k1,3,'$'`, normalizes the generated C source, and diffs it against `objc.exp` in `check-test`.

## Dependencies

The file depends on gperf plus external token constants and `enum rid` definitions.

## Integration points

It complements `c-parse.gperf` and `cplusplus.gperf` by covering the Objective-C front-end grammar surface.

## Risks

Like the other parser fixtures, semantic drift in token names or extension spellings can hide behind syntactically valid generated code.

## Test/build signals

The concrete signal is `objc.out` versus `objc.exp` during `make check-test`.

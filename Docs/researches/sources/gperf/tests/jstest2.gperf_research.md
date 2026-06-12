# Research: sources/gperf/tests/jstest2.gperf

## Purpose

This syntax-validation fixture upgrades the payload from plain strings to a mutable struct-backed record. It checks that typed tables generated with `-t` still compile and return the expected field values.

## Important APIs/data structures

The key type is `struct js_keyword { char * name; int token; }`. The inline `main` validates `resword->name` against the original `testdata[]` entries, again supporting both C and C++ generated symbol styles.

## Control flow

`check-lang-syntax` feeds it through `validate` with many option combinations centered on the `-t` struct-table path. Each generated file is compiled and executed immediately.

## Dependencies

Dependencies are gperf, `validate`, host C and C++ compilers, and the standard headers in the trailer.

## Integration points

It complements `jstest1.gperf` by covering the struct-table branch of the emitter rather than the simple string-return branch.

## Risks

The mutable `char *` field is part of the contract being exercised; changing it to `const` would shift the exact syntax surface under test and could hide or introduce const-correctness issues.

## Test/build signals

The build signal is successful compilation and execution for every `validate` permutation listed in `check-lang-syntax`.

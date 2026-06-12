# Research: sources/gperf/tests/jstest3.gperf

## Purpose

This fixture tests the same struct-table syntax as `jstest2.gperf`, but with a `const char *` payload field. It exists to pin down const-correct emitter behavior.

## Important APIs/data structures

The defining structure is `struct js_keyword { const char * name; int token; }`, and the trailer verifies `resword->name` values against the input data.

## Control flow

Like the other `jstest*` files, it is intended for repeated generation, compilation, and execution by the `validate` script under many emitter settings.

## Dependencies

It depends on gperf, `validate`, the local toolchain, and the generated API names that the trailer expects.

## Integration points

It provides a focused contrast with `jstest2.gperf`: same control path, different qualifier semantics.

## Risks

Const qualifiers are easy to lose in generator refactors; this file exists specifically to catch that class of regression.

## Test/build signals

Its signal is the same as the other language-syntax fixtures: all generated variants must compile and pass the embedded runtime assertions.

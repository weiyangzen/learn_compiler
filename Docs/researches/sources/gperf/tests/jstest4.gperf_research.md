# Research: sources/gperf/tests/jstest4.gperf

## Purpose

This fixture validates gperf output modes that store names indirectly in a shared string pool. It checks a more compact data layout than the previous `jstest*` files.

## Important APIs/data structures

The structure is `struct js_keyword { int name; int token; }`, and the trailer resolves hits through `stringpool + resword->name` rather than a direct pointer field.

## Control flow

The file participates in the same generate-compile-run validation style as the other `jstest*` fixtures, but its trailer explicitly tests string-pool offset semantics.

## Dependencies

It depends on gperf's string-pool emitter path, the `validate` script, and the same C/C++ compilation environment used by `check-lang-syntax`.

## Integration points

Within the `jstest` family, this is the compact-storage counterpart to the direct-pointer table cases.

## Risks

String-pool layout and offset typing are easy to break in generator changes, and the failure mode can compile cleanly while producing wrong runtime lookups.

## Test/build signals

The operative signal is successful execution of the trailer assertions after each `validate`-driven code generation pass.

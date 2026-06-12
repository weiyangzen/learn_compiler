# Research: sources/llvm-project/libcxx/test/std/input.output/file.streams/c.files/gets-removed.verify.cpp

## Purpose
This negative test verifies that removed C library function `gets` is not exposed through libc++ C file-stream headers in language modes where the standard removed it.

## Important APIs/data structures
The important surface is the C header declarations/macros exercised by `gets-removed.verify.cpp` together with libc++ test macros and any compile-time diagnostic annotations. 

## Control flow
The verify file includes the relevant C header and deliberately attempts to name `gets`, expecting compiler diagnostics annotated in the source.

## Dependencies
Direct dependencies are `<cstdio>`. Lit/build annotations are `UNSUPPORTED: c++03, c++11`.

## Integration points
The file connects libc++ standard C-header conformance with the broader input/output tests, making sure C file APIs remain visible or hidden as required.

## Risks
The main risk is accidentally reintroducing `gets`, which would expose an unsafe removed API and break standard conformance.

## Test/build signals
Expected signals are compile success for `.pass.cpp` or expected diagnostics for `.verify.cpp`; representative checks are The file relies on successful compilation or lit diagnostics rather than many runtime assertions..

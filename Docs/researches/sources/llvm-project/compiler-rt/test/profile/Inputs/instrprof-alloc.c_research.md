# Research: sources/llvm-project/compiler-rt/test/profile/Inputs/instrprof-alloc.c

## Purpose
This file is a Instrumentation profile support input. It supplies helper code, headers, DSOs, or small scenarios included by profile runtime tests.

## Important APIs/data structures
includes `<stdlib.h>`; defines or references key symbols `getFP`, `main`.
High-signal call sites or macros include `__real_calloc`, `__real_malloc`, `getFP`, `foo`, `foo2`, `void`, `__wrap_calloc`, `__wrap_malloc`, `main`, `FP`.

## Control flow
This support file has no standalone harness in the listed path; another profile or ORC test compiles, links, or loads it to exercise a particular runtime edge.

## Dependencies
Depends on `<stdlib.h>`.

## Integration points
Integrates as a support source compiled or included by higher-level profile tests, often to build DSOs, split translation units, or shared headers.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.

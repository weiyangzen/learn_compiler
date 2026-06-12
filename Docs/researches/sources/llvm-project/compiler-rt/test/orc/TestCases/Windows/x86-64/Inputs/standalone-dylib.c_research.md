# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/Inputs/standalone-dylib.c

## Purpose
This file is a ORC runtime regression input for Windows/x86-64. It provides a focused object, source, or IR scenario used by llvm-jitlink/lli ORC runtime tests. Source comments note: include <stdio.h> include <stdlib.h>

## Important APIs/data structures
includes `<stdio.h>`, `<stdlib.h>`; defines or references key symbols `Dtor`, `Ctor`.
High-signal call sites or macros include `printf`, `Dtor`, `Ctor`, `atexit`, `section`, `__declspec`, `allocate`, `int`.

## Control flow
This support file has no standalone harness in the listed path; another profile or ORC test compiles, links, or loads it to exercise a particular runtime edge.

## Dependencies
Depends on `<stdio.h>`, `<stdlib.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.

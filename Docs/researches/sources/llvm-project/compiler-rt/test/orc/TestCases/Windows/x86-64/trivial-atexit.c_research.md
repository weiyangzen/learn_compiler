# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/trivial-atexit.c

## Purpose
This file is a ORC initializer/destructor regression for Windows/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: CHECK: Entering main CHECK-NEXT: Meow

## Important APIs/data structures
includes `<stdio.h>`, `<stdlib.h>`; defines or references key symbols `meow`, `main`.
High-signal call sites or macros include `printf`, `meow`, `fflush`, `main`, `atexit`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang_cl`, `%clang`, `%llvm_jitlink`, `FileCheck`, `<stdio.h>`, `<stdlib.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
diagnostic or output wording changes can make checks brittle.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang_cl -MD -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `Entering main`; `Meow`.

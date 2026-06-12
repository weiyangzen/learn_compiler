# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/priority-static-initializer-three.c

## Purpose
This file is a ORC initializer/destructor regression for Windows/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: CHECK: init1 CHECK-NEXT: init2

## Important APIs/data structures
includes `<stdio.h>`; defines or references key symbols `init1`, `init2`, `init3`, `main`.
High-signal call sites or macros include `printf`, `section`, `__declspec`, `allocate`, `int`, `init1`, `init2`, `init3`, `main`, `fflush`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang_cl`, `%clang`, `%llvm_jitlink`, `FileCheck`, `<stdio.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
diagnostic or output wording changes can make checks brittle.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang_cl -MD -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `init1`; `init2`; `init3`.

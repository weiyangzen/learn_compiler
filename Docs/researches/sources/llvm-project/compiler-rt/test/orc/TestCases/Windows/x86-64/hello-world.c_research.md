# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/hello-world.c

## Purpose
This file is a ORC runtime regression input for Windows/x86-64. It provides a focused object, source, or IR scenario used by llvm-jitlink/lli ORC runtime tests. Source comments note: CHECK: Hello, world!

## Important APIs/data structures
includes `<stdio.h>`; defines or references key symbols `main`.
High-signal call sites or macros include `main`, `printf`, `fflush`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang_cl`, `%clang`, `%llvm_jitlink`, `FileCheck`, `<stdio.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
diagnostic or output wording changes can make checks brittle.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang_cl -MD -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`. Representative expectations mention `Hello, world!`.

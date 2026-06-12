# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/Generic/ctor-dtor.cpp

## Purpose
This file is a ORC initializer/destructor regression for Linux. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Check that constructors and destructors are run in the expected order.

## Important APIs/data structures
includes `<stdio.h>`; defines or references key symbols `void`, `ctors`, `ctors_101`, `ctors_102`, `ctors_103`, `dtors`, `dtors_101`, `dtors_102`, `dtors_103`, `main`.
High-signal call sites or macros include `puts`, `section`, `constructor`, `destructor`, `void`, `init_array`, `init_array_101`, `init_array_102`, `init_array_103`, `ctors`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `<stdio.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; diagnostic or output wording changes can make checks brittle.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t.o %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `system-linux && host-arch-compatible`. Uses FileCheck prefixes `CHECK`. Representative expectations mention `<init_array.101>`; `<init_array.102>`; `<init_array.103>`.

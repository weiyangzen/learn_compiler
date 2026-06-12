# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/ppc64/lljit-ehframe.cpp

## Purpose
This file is a ORC exception-frame regression for Linux/ppc64. It verifies that JIT-linked code publishes unwind metadata and handles C++ or platform exception machinery correctly. Source comments note: https://github.com/llvm/llvm-project/issues/175094

## Important APIs/data structures
includes `<stdio.h>`; defines or references key symbols `main`.
High-signal call sites or macros include `main`, `puts`.

## Control flow
Runtime control starts in `main`, throws/catches exceptions, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clangxx`, `%clang`, `%lli_orc_jitlink`, `FileCheck`, `<stdio.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; diagnostic or output wording changes can make checks brittle; unwind behavior depends on frame registration and libunwind/platform exception support.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clangxx -fPIC -emit-llvm -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `disabled`. Uses FileCheck prefixes `CHECK`. Representative expectations mention `catch`.

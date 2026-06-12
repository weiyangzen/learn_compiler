# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/x86-64/trivial-dlsym.c

## Purpose
This file is a ORC dynamic-library interop regression for Darwin/x86-64. It exercises JIT dlopen/dlclose/dlsym-style symbols and lifecycle behavior. Source comments note: Test that __orc_rt_macho_jit_dlsym works as expected.

## Important APIs/data structures
defines or references key symbols `printf`, `dlclose`, `main`.
High-signal call sites or macros include `printf`, `dlopen`, `dlsym`, `dlclose`, `main`, `ret_self`.

## Control flow
Runtime control starts in `main`, loads and queries dynamic-library symbols, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `dlopen`, `dlsym`, `orc_rt`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
diagnostic or output wording changes can make checks brittle; dynamic loader lifetime semantics vary by platform.

## Test/build signals
7 RUN command(s). Representative RUN command: `%clang -c -o %t.sym.o %p/Inputs/ret_self.S` Additional RUN lines cover 6 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `entering main`; `found "ret_self" at`; `address of "ret_self" is consistent`.

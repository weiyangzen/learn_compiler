# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/x86-64/trivial-jit-dlopen-nested.c

## Purpose
This file is a ORC dynamic-library interop regression for Darwin/x86-64. It exercises JIT dlopen/dlclose/dlsym-style symbols and lifecycle behavior. Source comments note: Test that __orc_rt_macho_jit_dlopen and __orc_rt_macho_jit_dlclose work as expected for a dlopen; dlclose; dlopen; dlclose; sequence: the first dlclose

## Important APIs/data structures
defines or references key symbols `printf`, `dlclose`, `main`.
High-signal call sites or macros include `printf`, `dlopen`, `dlclose`, `main`.

## Control flow
Runtime control starts in `main`, loads and queries dynamic-library symbols, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `not`, `dlopen`, `orc_rt`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
diagnostic or output wording changes can make checks brittle; dynamic loader lifetime semantics vary by platform.

## Test/build signals
6 RUN command(s). Representative RUN command: `%clang -c -o %t.inits.o %p/Inputs/standalone-ctor-and-cxa-atexit-dtor.S` Additional RUN lines cover 5 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `entering main`; `first dlopen`; `constructor`.

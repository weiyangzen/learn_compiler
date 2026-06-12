# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/trivial-jit-dlopen.c

## Purpose
This file is a ORC dynamic-library interop regression for Windows/x86-64. It exercises JIT dlopen/dlclose/dlsym-style symbols and lifecycle behavior. Source comments note: Test that __orc_rt_coff_jit_dlopen and __orc_rt_coff_jit_dlclose work as expected for a straightforward dlopen; dlclose sequence: first the

## Important APIs/data structures
includes `<stdio.h>`; defines or references key symbols `dlclose`, `main`.
High-signal call sites or macros include `printf`, `dlopen`, `dlclose`, `main`.

## Control flow
Runtime control starts in `main`, loads and queries dynamic-library symbols, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clang_cl`, `%clang`, `%llvm_jitlink`, `FileCheck`, `dlopen`, `orc_rt`, `<stdio.h>`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
diagnostic or output wording changes can make checks brittle; dynamic loader lifetime semantics vary by platform.

## Test/build signals
6 RUN command(s). Representative RUN command: `%clang_cl -MD -c -o %t.inits.o %p/Inputs/standalone-dylib.c` Additional RUN lines cover 5 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `entering main`; `constructor`; `destructor`.

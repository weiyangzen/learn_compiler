# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/static-initializer.cpp

## Purpose
This file is a ORC initializer/destructor regression for Windows/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order.

## Important APIs/data structures
defines or references key symbols `init`, `init2`, `main`.
High-signal call sites or macros include `llvm_jitlink_setTestResultOverride`, `init`, `init2`, `__declspec`, `main`.

## Control flow
Runtime control starts in `main`, executes a compact scenario and returns success or failure.

## Dependencies
Depends on `%clang_cl`, `%clang`, `%llvm_jitlink`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang_cl -MD -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). No FileCheck patterns are embedded in this file.

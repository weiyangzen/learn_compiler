# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/x86-64/trivial-atexit.S

## Purpose
This file is a ORC initializer/destructor regression for Linux/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Test that the runtime correctly interposes atexit. This test is disabled until a proper atexit interpose can be implemented:

## Important APIs/data structures
defines or references key symbols `main`, `_ZN6OnExitD2Ev`; uses object sections `.text._ZN6OnExitD2Ev,"axG",@progbits,_ZN6OnExitD2Ev,comdat`.
High-signal call sites or macros include `GOTPCREL`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `not`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `disabled`. No FileCheck patterns are embedded in this file.

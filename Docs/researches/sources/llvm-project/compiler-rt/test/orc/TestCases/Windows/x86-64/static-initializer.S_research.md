# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Windows/x86-64/static-initializer.S

## Purpose
This file is a ORC initializer/destructor regression for Windows/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Test that basic COFF static initializers work. The main function in this test returns the expression a + b + c + 1. a is initialzed as -1 and c is

## Important APIs/data structures
defines or references key symbols `init`, `init2`, `main`, `a`, `b`, `c`, `_GLOBAL__sub_I_static_initializer.cpp`; uses object sections `.CRT$XCU,"dr"`.
High-signal call sites or macros include `a`, `c`, `b`, `__imp_llvm_jitlink_setTestResultOverride`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
object-format section names, relocations, and symbol spellings are architecture-sensitive.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). No FileCheck patterns are embedded in this file.

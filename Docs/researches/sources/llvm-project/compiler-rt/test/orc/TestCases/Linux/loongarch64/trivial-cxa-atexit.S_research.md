# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/loongarch64/trivial-cxa-atexit.S

## Purpose
This file is a ORC initializer/destructor regression for Linux/loongarch64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Test that the runtime correctly interposes ___cxa_atexit.

## Important APIs/data structures
defines or references key symbols `on_exit`, `main`.
High-signal call sites or macros include `plt`, `got_pc_hi20`, `got_pc_lo12`, `pc_hi20`, `pc_lo12`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `__cxa_atexit`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
object-format section names, relocations, and symbol spellings are architecture-sensitive.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). No FileCheck patterns are embedded in this file.

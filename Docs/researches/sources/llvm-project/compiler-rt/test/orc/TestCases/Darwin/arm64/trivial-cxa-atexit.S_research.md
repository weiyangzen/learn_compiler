# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/arm64/trivial-cxa-atexit.S

## Purpose
This file is a ORC initializer/destructor regression for Darwin/arm64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Test that the runtime correctly interposes ___cxa_atexit.

## Important APIs/data structures
defines or references key symbols `_main`, `__ZN6OnExitD1Ev`, `__ZN6OnExitD2Ev`, `LBB0_3`; uses object sections `__TEXT,__text,regular,pure_instructions`.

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

# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/aarch64/trivial-tls.S

## Purpose
This file is a ORC thread-local storage regression for Linux/aarch64. It validates platform TLS/TLV model handling in JIT-linked code. Source comments note: Test that basic ELF TLS work by adding together TLSs with values 0, 1, and -1, and returning the result (0 for success). This setup

## Important APIs/data structures
defines or references key symbols `main`, `x`, `y`, `z`; uses object sections `.tdata,"awT",@progbits`, `.tbss,"awT",@nobits`.
High-signal call sites or macros include `result`, `initialized`.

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

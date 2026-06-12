# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/ppc64/trivial-tls.S

## Purpose
This file is a ORC thread-local storage regression for Linux/ppc64. It validates platform TLS/TLV model handling in JIT-linked code. Source comments note: https://github.com/llvm/llvm-project/issues/175094

## Important APIs/data structures
defines or references key symbols `main`, `x`, `y`, `z`; uses object sections `.tbss,"awT",@nobits`, `.tdata,"awT",@progbits`.
High-signal call sites or macros include `__tls_get_addr`, `result`, `initialized`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `disabled`. No FileCheck patterns are embedded in this file.

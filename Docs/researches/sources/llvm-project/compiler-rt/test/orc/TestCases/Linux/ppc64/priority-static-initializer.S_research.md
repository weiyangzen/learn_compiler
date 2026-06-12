# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/ppc64/priority-static-initializer.S

## Purpose
This file is a ORC initializer/destructor regression for Linux/ppc64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Test that ELF static initializers with different constructor priorities work and are executed in the proper order.

## Important APIs/data structures
defines or references key symbols `constructor.100`, `constructor.200`, `constructor.65535`, `destructor`, `main`; uses object sections `.rodata.str1.1,"aMS",@progbits,1`, `.init_array.100,"aw",@init_array`, `.init_array.200,"aw",@init_array`, `.init_array,"aw",@init_array`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `__cxa_atexit`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive; diagnostic or output wording changes can make checks brittle.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `disabled`. Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `constructor 100`; `constructor 200`; `constructor 65535`.

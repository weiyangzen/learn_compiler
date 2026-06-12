# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/FreeBSD/x86-64/priority-static-initializer.S

## Purpose
This file is a ORC initializer/destructor regression for FreeBSD/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Test that ELF static initializers with different constructor priorities work and are executed in the proper order.

## Important APIs/data structures
defines or references key symbols `destructor`, `main`, `constructor.65535`, `constructor.200`, `constructor.100`; uses object sections `.rodata.str1.1,"aMS",@progbits,1`, `.init_array.100,"aw",@init_array`, `.init_array.200,"aw",@init_array`, `.init_array,"aw",@init_array`.
High-signal call sites or macros include `d`, `str`, `local`, `__dso_handle`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `__cxa_atexit`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
object-format section names, relocations, and symbol spellings are architecture-sensitive; diagnostic or output wording changes can make checks brittle.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`, `CHECK-NEXT`. Representative expectations mention `constructor 100`; `constructor 200`; `constructor 65535`.

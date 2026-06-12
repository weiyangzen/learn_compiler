# Research: sources/llvm-project/bolt/test/AArch64/update-weak-reference-symbol.s

## Purpose
- This test checks whether BOLT can correctly handle relocations against weak symbols.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: wow, func_2, .LC0, .LC1.
- Assembler directives include .text, .weak, .global, .type, .section, .LC0:, .xword, .LC1:.
- Section references include .rodata.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags -Wl,-z,notext -shared -Wl,-q %s -o %t.so | RUN: llvm-bolt %t.so -o %t.so.bolt | RUN: llvm-nm -n %t.so.bolt > %t.out.txt | RUN: llvm-objdump -z -dj .rodata %t.so.bolt >> %t.out.txt | RUN: FileCheck %s --input-file=%t.out.txt
- The fixture-level code/data symbols that BOLT is expected to discover include wow, func_2, .LC0, .LC1.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-objdump, llvm-nm, not.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 34 lines, 789 bytes.
- RUN directives: 5.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK: w func_1; CHECK: {{0+}}[[#%x,ADDR:]] W func_2; CHECK: {{.*}} <.rodata>:; CHECK-NEXT: {{.*}} .word 0x00000000

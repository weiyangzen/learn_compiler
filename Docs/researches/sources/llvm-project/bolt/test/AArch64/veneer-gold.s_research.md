# Research: sources/llvm-project/bolt/test/AArch64/veneer-gold.s

## Purpose
- This test checks that the gold linker style veneer are properly handled by BOLT. Strip .rela.mytext section to simulate inserted by a linker veneers that does not contain relocations.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: dummy, foo, foo2, _start, .L0, .L1, .L2.
- Assembler directives include .text, .balign, .global, .type, .size, .section, .L0:, .xword, .L1:, .L2:.
- Section references include section.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown \ | RUN:   %s -o %t.o | RUN: %clang %cflags -fPIC -pie %t.o -o %t.exe -nostdlib \ | RUN:    -fuse-ld=lld -Wl,--no-relax -Wl,-q | RUN: llvm-objcopy --remove-section .rela.mytext %t.exe | ... (10 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include dummy, foo, foo2, _start, .L0, .L1, .L2.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, llvm-objdump, llvm-objcopy.
- Requires LLD-specific linking behavior in the test pipeline.
- Exercises or documents GNU gold-style linker output expectations.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Veneer/thunk tests can become brittle when linker thunk placement, section stripping, or branch-range heuristics change.

## Test/Build Signals
- Source size: 74 lines, 1571 bytes.
- RUN directives: 10.
- FileCheck coverage uses CHECK, CHECK-NEXT, CHECKVENEER, CHECKVENEER-NEXT and samples expectations such as: CHECK: <foo>:; CHECK-NEXT: {{.*}} bl {{.*}} <foo2>; CHECK: <foo2>:; CHECK-NEXT: {{.*}} bl {{.*}} <foo2>

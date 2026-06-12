# Research: sources/llvm-project/bolt/test/AArch64/veneer-lite-mode.s

## Purpose
- Check that llvm-bolt correctly handles veneers in lite mode. Constant island at the end of function foo makes it larger than 128MB thus a veneer is needed to call foo from _start. Check that BOLT recognizes the veneer in lite mode even when the veneer is
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: foo, _start.
- Assembler directives include .text, .global, .type, .space, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown %s -o %t.o | RUN: link_fdata %s %t.o %t.fdata | RUN: llvm-strip --strip-unneeded %t.o | RUN: %clang %cflags %t.o -o %t.exe -nostdlib -Wl,-q | RUN: llvm-objdump --disassemble-symbols=_start %t.exe \ | ... (8 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include foo, _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, llvm-objdump, llvm-strip, link_fdata, rm.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Veneer/thunk tests can become brittle when linker thunk placement, section stripping, or branch-range heuristics change.

## Test/Build Signals
- Source size: 40 lines, 1233 bytes.
- RUN directives: 8.
- FileCheck coverage uses CHECK-INPUT-LABEL, CHECK-INPUT-NEXT, CHECK-BOLT-LABEL, CHECK-BOLT, CHECK-BOLT-SAME and samples expectations such as: CHECK-INPUT-LABEL: <_start>:; CHECK-INPUT-NEXT:    bl {{.*}} <__AArch64ADRPThunk_foo>; CHECK-BOLT-LABEL: Binary Function "_start"; CHECK-BOLT: bl

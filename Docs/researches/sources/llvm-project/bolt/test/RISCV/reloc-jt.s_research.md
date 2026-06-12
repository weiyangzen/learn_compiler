# Research: sources/llvm-project/bolt/test/RISCV/reloc-jt.s

## Purpose
- / NOTE: assign section addresses explicitly to make the symbol difference / calculation below less fragile.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, .LBB0_0, .LBB0_1, .LJTI0_0.
- Assembler directives include .text, .globl, .p2align, .LBB0_0:, .LBB0_1:, .size, .data, .LJTI0_0:, .word.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -Wl,--image-base=0,--section-start=.text=0x1000,--section-start=.data=0x2000 -o %t %s | RUN: llvm-bolt -o %t.bolt %t | RUN: llvm-readelf -x .data %t.bolt | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start, .LBB0_0, .LBB0_1, .LJTI0_0.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-readelf.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 28 lines, 674 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK: Hex dump of section '.data':; CHECK-NEXT: 0x00002000 0ee03f00

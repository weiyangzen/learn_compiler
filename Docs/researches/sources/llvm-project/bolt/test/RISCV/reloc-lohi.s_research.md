# Research: sources/llvm-project/bolt/test/RISCV/reloc-lohi.s

## Purpose
- Assembly test that exercises BOLT relocation parsing, preservation, and rewritten-address handling.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: d, _start.
- Assembler directives include .data, .globl, .p2align, .dword, .text, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv64 -filetype=obj -o %t.o %s | RUN: ld.lld -q -o %t %t.o | RUN: llvm-bolt --print-cfg --print-only=_start -o %t.null %t \ | RUN:    | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include d, _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 26 lines, 564 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK-LABEL, CHECK, CHECK-NEXT and samples expectations such as: CHECK-LABEL: Binary Function "_start" after building cfg {; CHECK:      lui t0, %hi(d); CHECK-NEXT: ld t0, %lo(d)(t0); CHECK-NEXT: lui t0, %hi(d)

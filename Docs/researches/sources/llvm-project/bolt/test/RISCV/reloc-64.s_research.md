# Research: sources/llvm-project/bolt/test/RISCV/reloc-64.s

## Purpose
- SYM: {{0+}}400000 {{.*}} _start{{$}} DATA: Hex dump of section '.data': DATA-NEXT: 00004000 00000000
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: d, _start.
- Assembler directives include .data, .globl, .p2align, .dword, .text, .reloc, .size.
- Relocation tokens present: R_RISCV_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv64 -filetype=obj -o %t.o %s | RUN: ld.lld -q -o %t %t.o | RUN: llvm-bolt -o %t.bolt %t | RUN: llvm-readelf -s %t.bolt | FileCheck --check-prefix=SYM %s | RUN: llvm-readelf -x .data %t.bolt | FileCheck --check-prefix=DATA %s
- The fixture-level code/data symbols that BOLT is expected to discover include d, _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck, llvm-readelf.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 26 lines, 631 bytes.
- RUN directives: 5.
- No local CHECK directives were found.

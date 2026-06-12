# Research: sources/llvm-project/bolt/test/RISCV/reloc-32.s

## Purpose
- / RV32 counterpart of reloc-64.s — tests R_RISCV_32 relocation parsing. / Verifies BOLT can read an RV32 ELF with R_RISCV_32 data relocations.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: d, _start.
- Assembler directives include .data, .globl, .p2align, .word, .text, .reloc, .size.
- Relocation tokens present: R_RISCV_32, R_RISCV_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv32 -filetype=obj -o %t.o %s | RUN: ld.lld -q -o %t %t.o | RUN: llvm-bolt -o %t.bolt %t 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include d, _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 23 lines, 538 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: BOLT-INFO: Target architecture: riscv32; CHECK: BOLT-INFO: enabling relocation mode

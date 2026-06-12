# Research: sources/llvm-project/bolt/test/RISCV/reloc-label-diff.s

## Purpose
- Force BOLT into relocation mode
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, _test_end.
- Assembler directives include .text, .option, .globl, .p2align, .reloc, .size, .data, .word.
- Relocation tokens present: R_RISCV_NONE, R_RISCV_ADD32, R_RISCV_SUB32.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -o %t %s | RUN: llvm-bolt -o %t.bolt %t | RUN: llvm-readelf -x .data %t.bolt | FileCheck %s | RUN: llvm-mc -triple riscv32 -filetype=obj -o %t.rv32.o %s | RUN: ld.lld -q -o %t.rv32 %t.rv32.o | ... (7 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start, _test_end.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, llvm-readelf.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 29 lines, 799 bytes.
- RUN directives: 7.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: Hex dump of section '.data':; CHECK: 0x{{.*}} 04000000

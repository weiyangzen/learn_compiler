# Research: sources/llvm-project/bolt/test/RISCV/reloc-abs.s

## Purpose
- Assembly test that exercises BOLT relocation parsing, preservation, and rewritten-address handling.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: d, _start.
- Assembler directives include .data, .globl, .p2align, .dword, .text, .option, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -Wl,--defsym='__global_pointer$'=0x2800 -o %t %s | RUN: llvm-bolt --print-cfg --print-only=_start -o %t.null %t \ | RUN:    | FileCheck %s | RUN: llvm-mc -triple riscv32 -mattr=+c -filetype=obj -o %t.rv32.o %s | RUN: ld.lld -q --defsym='__global_pointer$'=0x2800 -o %t.rv32 %t.rv32.o | ... (7 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include d, _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 29 lines, 804 bytes.
- RUN directives: 7.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK: Binary Function "_start" after building cfg {; CHECK: auipc gp, %pcrel_hi(__global_pointer$); CHECK-NEXT: addi gp, gp, %pcrel_lo(

# Research: sources/llvm-project/bolt/test/RISCV/static-pie.s

## Purpose
- / Check BOLT's handling of a static PIE binary (ET_DYN with PT_DYNAMIC / but no PT_INTERP) on RISC-V. On RV32 BOLT currently only supports / statically linked, non-PIE binaries, so the input must be rejected / with a clear error. On RV64 the same input is supported and BOLT
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .text, .globl, .p2align, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv32 -filetype=obj -o %t.rv32.o %s | RUN: ld.lld -pie -q -o %t.rv32 %t.rv32.o | RUN: not llvm-bolt -o %t.rv32.bolted %t.rv32 2>&1 \ | RUN:     | FileCheck --check-prefix=RV32 %s | RUN: llvm-mc -triple riscv64 -filetype=obj -o %t.rv64.o %s | ... (8 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck, not.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 29 lines, 1043 bytes.
- RUN directives: 8.
- No local CHECK directives were found.

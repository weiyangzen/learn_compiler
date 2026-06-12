# Research: sources/llvm-project/bolt/test/RISCV/reloc-rvc-branch.s

## Purpose
- Assembly test that exercises BOLT relocation parsing, preservation, and rewritten-address handling.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .text, .globl, .p2align, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -o %t %s | RUN: llvm-bolt --print-cfg --print-only=_start -o %t.null %t \ | RUN:    | FileCheck %s | RUN: llvm-mc -triple riscv32 -mattr=+c -filetype=obj -o %t.rv32.o %s | RUN: ld.lld -q -o %t.rv32 %t.rv32.o | ... (7 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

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
- Source size: 20 lines, 549 bytes.
- RUN directives: 7.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: Binary Function "_start" after building cfg {; CHECK: {{(c.)?}}beqz a0, .Ltmp0; CHECK: .Ltmp0

# Research: sources/llvm-project/bolt/test/RISCV/mapping-syms.s

## Purpose
- / FIXME llvm-mc is used instead of clang because we need a recent change in / the RISC-V MC layer (D153260). Once that one is released, we can switch to / clang. (Note that the pre-merge check buildbots use the system's clang). / Check that .word is not disassembled by BOLT
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .text, .globl, .p2align, .word.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv64 -mattr=+c -filetype obj -o %t.o %s | RUN: ld.lld -o %t %t.o | RUN: llvm-bolt --print-cfg --print-only=_start -o %t.bolt %t 2>&1 | FileCheck %s | RUN: llvm-objdump -d %t.bolt | FileCheck --check-prefix=CHECK-OBJDUMP %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck, llvm-objdump.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 27 lines, 878 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK-NOT, CHECK, CHECK-OBJDUMP, CHECK-OBJDUMP-NEXT and samples expectations such as: CHECK-NOT: BOLT-WARNING; CHECK: 00000000: nop; CHECK: 00000002: ret; CHECK-OBJDUMP: <_start>:

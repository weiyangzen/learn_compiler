# Research: sources/llvm-project/bolt/test/RISCV/internal-func-reloc.s

## Purpose
- / Check that functions with internal relocations are considered "simple" and / get transformed by BOLT. The tests rely on the "remove-nops" optimization: / if nops got removed from the function, it got transformed by BOLT.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, f, g.
- Assembler directives include .text, .globl, .p2align, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv64 -filetype=obj -o %t.o %s | RUN: ld.lld --emit-relocs -o %t %t.o | RUN: llvm-bolt -o %t.bolt %t | RUN: llvm-objdump -d %t.bolt | FileCheck %s | RUN: llvm-mc -triple riscv32 -filetype=obj -o %t.rv32.o %s | ... (8 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start, f, g.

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
- Source size: 43 lines, 1039 bytes.
- RUN directives: 8.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK: <_start>:; CHECK-NEXT: j 0x{{.*}} <_start>; CHECK: <f>:; CHECK-NEXT: auipc a0, [[#]]
- Instruction mix signal: j (1).

# Research: sources/llvm-project/bolt/test/RISCV/reorder-blocks-reverse.s

## Purpose
- Assembly test that exercises BOLT relocation parsing, preservation, and rewritten-address handling.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .text, .globl, .p2align, .reloc, .size.
- Relocation tokens present: R_RISCV_BRANCH.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -o %t %s | RUN: llvm-bolt --reorder-blocks=reverse -o %t.bolt %t | RUN: llvm-objdump -d --no-show-raw-insn %t.bolt | FileCheck %s | RUN: llvm-mc -triple riscv32 -mattr=+c -filetype=obj -o %t.rv32.o %s | RUN: ld.lld -q -o %t.rv32 %t.rv32.o | ... (7 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, llvm-objdump.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 36 lines, 1105 bytes.
- RUN directives: 7.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK: {{.*}}00 <_start>:; CHECK-NEXT:   {{.*}}00:       beq t0, t1, {{.*}} <_start+0x10>; CHECK-NEXT:   {{.*}}04:       j {{.*}} <_start+0x16>; CHECK-NEXT:   {{.*}}08:       ret
- Instruction mix signal: j (1).

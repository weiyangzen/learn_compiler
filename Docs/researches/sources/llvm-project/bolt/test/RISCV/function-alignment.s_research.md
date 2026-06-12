# Research: sources/llvm-project/bolt/test/RISCV/function-alignment.s

## Purpose
- Test that BOLT uses a minimum function alignment of 4 (or 2 for RVC) bytes.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, dummy.
- Assembler directives include .text, .byte, .balign, .globl, .type, .reloc, .size.
- Relocation tokens present: R_RISCV_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple=riscv64 -filetype=obj -o %t.o %s | RUN: ld.lld -q -o %t %t.o | RUN: llvm-bolt --align-functions=1 --use-old-text=0 -o %t.bolt %t | RUN: llvm-nm -n %t.bolt | FileCheck %s | RUN: llvm-mc -triple=riscv64 -mattr=+c -filetype=obj -o %t-c.o %s | ... (16 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start, dummy.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck, llvm-nm.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 48 lines, 1548 bytes.
- RUN directives: 16.
- FileCheck coverage uses CHECK, CHECK-NEXT, CHECK-C, CHECK-C-NEXT and samples expectations such as: CHECK:      {{[048c]}} T _start; CHECK-NEXT: {{[048c]}} T dummy; CHECK-C:      {{[02468ace]}} T _start; CHECK-C-NEXT: {{[02468ace]}} T dummy

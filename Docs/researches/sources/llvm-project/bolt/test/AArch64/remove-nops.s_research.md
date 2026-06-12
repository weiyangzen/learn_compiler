# Research: sources/llvm-project/bolt/test/AArch64/remove-nops.s

## Purpose
- Verify that llvm-bolt removes nop instructions from functions with indirect branches that have defined control flow.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .section, .align, .globl, .type, .size, .reloc.
- Section references include .text.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown %s -o %t.o | RUN: %clang %cflags --target=aarch64-unknown-linux %t.o -o %t.exe -Wl,-q | RUN: llvm-bolt %t.exe -o %t.bolt --print-normalized 2>&1 | FileCheck %s | RUN: llvm-objdump -d --disassemble-symbols=_start %t.bolt \ | RUN:   | FileCheck %s --check-prefix=CHECK-OBJDUMP
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

## Dependencies
- Lit constraints: REQUIRES: system-linux.
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, llvm-objdump, rm.
- The test is Linux-specific through lit `system-linux` gating.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 28 lines, 801 bytes.
- RUN directives: 5.
- FileCheck coverage uses CHECK-OBJDUMP-LABEL, CHECK-OBJDUMP-NOT, CHECK-LABEL, CHECK-NOT, CHECK and samples expectations such as: CHECK-OBJDUMP-LABEL: _start; CHECK-OBJDUMP-NOT: nop; CHECK-LABEL: Binary Function "_start"; CHECK-NOT: nop
- Feature gates observed: REQUIRES: system-linux.

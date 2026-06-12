# Research: sources/llvm-project/bolt/test/AArch64/relocation-type-print.s

## Purpose
- Verify that llvm-bolt correctly prints relocation types.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .section, .align, .globl, .type, .size.
- Section references include .text.
- Relocation tokens present: R_AARCH64_ADR_PREL_PG_HI21, R_AARCH64_ADD_ABS_LO12_NC.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags -nostartfiles %s -o %t.exe -Wl,-q,--no-relax | RUN: llvm-bolt %t.exe --print-cfg --print-relocations -o %t.bolt \ | RUN:   | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

## Dependencies
- Lit constraints: REQUIRES: system-linux.
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck.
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
- Source size: 24 lines, 518 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK, CHECK-SAME, CHECK-NEXT and samples expectations such as: CHECK: adrp; CHECK-SAME: R_AARCH64_ADR_PREL_PG_HI21; CHECK-NEXT: add; CHECK-SAME: R_AARCH64_ADD_ABS_LO12_NC
- Feature gates observed: REQUIRES: system-linux.

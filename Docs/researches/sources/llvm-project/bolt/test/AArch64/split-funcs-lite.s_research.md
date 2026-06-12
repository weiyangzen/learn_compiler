# Research: sources/llvm-project/bolt/test/AArch64/split-funcs-lite.s

## Purpose
- This test checks that tentative code layout for cold blocks always runs. It commonly happens when using lite mode with split functions.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: foo, .entry_bb, .Lcold_bb1.
- Assembler directives include .text, .globl, .type, .entry_bb:, .Lcold_bb1:, .reloc.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags -o %t %s | RUN: %clang %s %cflags -Wl,-q -o %t | RUN: link_fdata --no-lbr %s %t %t.fdata | RUN: llvm-bolt %t -o %t.bolt --data %t.fdata -split-functions \ | RUN:   -debug 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include foo, .entry_bb, .Lcold_bb1.

## Dependencies
- Lit constraints: REQUIRES: system-linux, asserts.
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, link_fdata.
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
- Source size: 27 lines, 639 bytes.
- RUN directives: 5.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: foo{{.*}} cold tentative: {{.*}}
- Feature gates observed: REQUIRES: system-linux, asserts.

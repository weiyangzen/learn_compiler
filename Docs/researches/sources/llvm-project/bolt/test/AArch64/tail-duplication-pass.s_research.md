# Research: sources/llvm-project/bolt/test/AArch64/tail-duplication-pass.s

## Purpose
- Tests TailDuplication for moderate (--tail-duplication=moderate) and aggressive (--tail-duplication=aggressive) modes. The test uses a hot edge to a tail block and checks that a duplicated tail block is created and has the correct predecessor. FDATA: 1 main 4 1 main #.BB2# 0 10
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: main, .BB0, .BB1, .BB2, .Lend.
- Assembler directives include .text, .globl, .type, .BB0:, .BB1:, .BB2:, .reloc, .Lend:.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown %s -o %t.o | RUN: link_fdata %s %t.o %t.fdata | RUN: %clang %cflags --target=aarch64-unknown-linux %t.o -o %t.exe -Wl,-q | RUN: llvm-bolt %t.exe --data %t.fdata --reorder-blocks=none \ | RUN:    --print-finalized --tail-duplication=moderate \ | ... (10 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include main, .BB0, .BB1, .BB2, .Lend.

## Dependencies
- Lit constraints: REQUIRES: system-linux.
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, link_fdata.
- The test is Linux-specific through lit `system-linux` gating.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.
- Control-flow layout expectations are sensitive to BOLT pass ordering and profile interpretation.

## Test/Build Signals
- Source size: 45 lines, 1797 bytes.
- RUN directives: 10.
- FileCheck coverage uses CHECK, CHECK-LABEL, CHECK-NEXT, CHECK-NOLOOP-LABEL, CHECK-NOLOOP-NEXT and samples expectations such as: CHECK: BOLT-INFO: tail duplication modified 1 ({{.*}}%) functions; duplicated 1 blocks (4 bytes) responsible for {{.*}} dynamic executions ({{.*}}% of all block executions); CHECK: BB Layout   : .LBB00, .Ltail-dup0, .Ltmp0, .Ltmp1; CHECK-LABEL: .LBB00 (1 instructions, align : 1); CHECK-NEXT:   Entry Point
- Feature gates observed: REQUIRES: system-linux.
- Instruction mix signal: b (1).

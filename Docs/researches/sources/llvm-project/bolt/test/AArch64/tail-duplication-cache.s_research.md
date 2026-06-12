# Research: sources/llvm-project/bolt/test/AArch64/tail-duplication-cache.s

## Purpose
- Tests TailDuplication cache mode (--tail-duplication=cache) with two profiles: one that triggers duplication and one that does not. A test where the tail is duplicated to eliminate an unconditional jump. FDATA: 1 main #.BB0_br# 1 main #.BB4# 0 100
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: main, .BB0, .BB0_br, .BB1, .BB1_br, .BB2, .BB3, .BB3_br, .BB4, .Lend.
- Assembler directives include .text, .globl, .type, .size, .BB0:, .BB0_br:, .BB1:, .BB1_br:, .BB2:, .BB3:, .BB3_br:, .BB4:, .reloc, .Lend:.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown %s -o %t.o | RUN: link_fdata %s %t.o %t.fdata | RUN: link_fdata %s %t.o %t.fdata2 "FDATA2" | RUN: %clang %cflags --target=aarch64-unknown-linux %t.o -o %t.exe -Wl,-q | RUN: llvm-bolt %t.exe --data %t.fdata --reorder-blocks=none \ | ... (9 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include main, .BB0, .BB0_br, .BB1, .BB1_br, .BB2, .BB3, .BB3_br, .BB4, .Lend.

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
- Source size: 70 lines, 2530 bytes.
- RUN directives: 9.
- FileCheck coverage uses CHECK, CHECK-LABEL, CHECK-NEXT, CHECK2 and samples expectations such as: CHECK: BOLT-INFO: tail duplication modified 1 ({{.*}}%) functions; duplicated 1 blocks (20 bytes) responsible for 50 dynamic executions ({{.*}}% of all block executions); CHECK: BB Layout   : .LBB00, .Ltmp0, .Ltmp1, .Ltmp2, .Ltmp3, .Ltmp4, .Ltmp5, .Ltail-dup0, .Ltmp6; CHECK-LABEL: .Ltail-dup0 (5 instructions, align : 1); CHECK-NEXT:   Exec Count : {{.*}}
- Feature gates observed: REQUIRES: system-linux.
- Instruction mix signal: b (1).

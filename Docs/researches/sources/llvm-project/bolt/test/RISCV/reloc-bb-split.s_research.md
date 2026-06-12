# Research: sources/llvm-project/bolt/test/RISCV/reloc-bb-split.s

## Purpose
- / The local label is used for %pcrel_lo as well as a jump target so a new / basic block should start there.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: d, _start.
- Assembler directives include .data, .globl, .p2align, .dword, .text, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -o %t %s | RUN: llvm-bolt --print-cfg --print-only=_start -o %t.null %t \ | RUN:    | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include d, _start.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 42 lines, 992 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK-LABEL, CHECK, CHECK-NEXT and samples expectations such as: CHECK-LABEL: Binary Function "_start" after building cfg {; CHECK-LABEL: {{^}}.LBB00; CHECK: nop; CHECK-LABEL: {{^}}.Ltmp0
- Instruction mix signal: j (1).

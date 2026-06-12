# Research: sources/llvm-project/bolt/test/RISCV/branch-no-secondary-entry.s

## Purpose
- / Test that no secondary entry points are created for basic block labels used / by branches.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .globl, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -o %t %s | RUN: llvm-bolt -print-cfg -o %t.null %t 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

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
- Source size: 18 lines, 427 bytes.
- RUN directives: 2.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: Binary Function "_start" after building cfg {; CHECK: IsMultiEntry: 0; CHECK: beq t0, t1, .Ltmp0; CHECK: {{^}}.Ltmp0

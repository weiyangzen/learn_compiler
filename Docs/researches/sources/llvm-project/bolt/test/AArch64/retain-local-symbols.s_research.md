# Research: sources/llvm-project/bolt/test/AArch64/retain-local-symbols.s

## Purpose
- Check that BOLT retains named local symbols (assembly labels) inside functions and updates their addresses to reflect the output layout.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, loop_start, loop_end, helper.
- Assembler directives include .text, .global, .type, .reloc.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags %s -o %t.exe -Wl,-q | RUN: llvm-bolt %t.exe -o %t.bolt -lite=false | RUN: llvm-nm -n %t.bolt | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start, loop_start, loop_end, helper.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-nm.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 30 lines, 592 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: T _start; CHECK: t loop_start; CHECK: t loop_end; CHECK: t helper

# Research: sources/llvm-project/bolt/test/AArch64/rseq.s

## Purpose
- Check that llvm-bolt avoids optimization of functions referenced from __rseq_cs section, i.e. containing critical sections and abort handlers used by restartable sequences in tcmalloc.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, .L1, .L2, .L3.
- Assembler directives include .text, .reloc, .global, .type, .L1:, .L2:, .size, .section, .long, .L3:, .balign, .quad.
- Section references include __rseq_abort, __rseq_cs.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags %s -o %t -nostdlib -no-pie -Wl,-q | RUN: llvm-bolt %t -o %t.bolt --print-cfg 2>&1 | FileCheck %s | RUN: %clang %cflags %s -o %t.pie -nostdlib -pie -Wl,-q | RUN: llvm-bolt %t.pie -o %t.pie.bolt 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start, .L1, .L2, .L3.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.
- Restartable-sequence metadata must not be optimized as ordinary code references, or runtime semantics can be broken.

## Test/Build Signals
- Source size: 36 lines, 977 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: restartable sequence reference detected in _start; CHECK: restartable sequence reference detected in __rseq_abort
- Instruction mix signal: b (1).

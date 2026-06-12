# Research: sources/llvm-project/bolt/test/AArch64/r_aarch64_prelxx.s

## Purpose
- This test checks processing of R_AARCH64_PREL64/32/16 relocations S + A - P = Value S = P - A + Value
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, dummy, datatable.
- Assembler directives include .section, .align, .globl, .type, .word, .data, .hword, .xword.
- Section references include .text, .dummy.
- Relocation tokens present: R_AARCH64_PREL64, R_AARCH64_PREL16, R_AARCH64_PREL32.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags -nostartfiles -nostdlib %s -o %t.exe -mlittle-endian \ | RUN:     -Wl,-q -Wl,-z,max-page-size=4 -Wl,--no-relax | RUN: llvm-readelf -Wa %t.exe | FileCheck %s -check-prefix=CHECKPREL | RUN: llvm-bolt %t.exe -o %t.bolt | RUN: llvm-objdump -D %t.bolt | FileCheck %s --check-prefix=CHECKPREL32 | ... (6 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start, dummy, datatable.

## Dependencies
- Lit constraints: REQUIRES: system-linux.
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-readelf, llvm-objdump.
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
- Source size: 53 lines, 1482 bytes.
- RUN directives: 6.
- FileCheck coverage uses CHECKPREL, CHECKPREL-NEXT, CHECKPREL32, CHECKPREL32-NEXT, CHECKPREL64, CHECKPREL64-NEXT and samples expectations such as: CHECKPREL:       R_AARCH64_PREL16      {{.*}} .dummy + 0; CHECKPREL-NEXT:  R_AARCH64_PREL32      {{.*}} _start + 4; CHECKPREL-NEXT:  R_AARCH64_PREL64      {{.*}} _start + 8; CHECKPREL32: [[#%x,DATATABLEADDR:]] <datatable>:
- Feature gates observed: REQUIRES: system-linux.

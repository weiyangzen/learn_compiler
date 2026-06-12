# Research: sources/llvm-project/bolt/test/RISCV/reloc-tls.s

## Purpose
- Assembly test that exercises BOLT relocation parsing, preservation, and rewritten-address handling.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: tls_le, _start, tls_ie, i.
- Assembler directives include .text, .globl, .p2align, .size, .section, .type, .quad.
- Section references include .tbss.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv64 -filetype obj -o %t.o %s | RUN: ld.lld --emit-relocs -o %t %t.o | RUN: llvm-bolt --print-cfg --print-only=tls_le,tls_ie -o %t.null %t \ | RUN:    | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include tls_le, _start, tls_ie, i.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- TLS relocation behavior differs across linkers, shared-library mode, and target ABI details.

## Test/Build Signals
- Source size: 44 lines, 1020 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK-LABEL, CHECK, CHECK-NEXT and samples expectations such as: CHECK-LABEL: Binary Function "tls_le{{.*}}" after building cfg {; CHECK:      lui a5, 0x0; CHECK-NEXT: add a5, a5, tp; CHECK-NEXT: lw t0, 0x0(a5)

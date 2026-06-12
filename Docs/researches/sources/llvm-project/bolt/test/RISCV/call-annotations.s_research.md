# Research: sources/llvm-project/bolt/test/RISCV/call-annotations.s

## Purpose
- / Test that annotations are properly carried over to fixed calls. / Note that --enable-bat is used to force offsets to be kept.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: f, _start, long_tail, compressed_tail.
- Assembler directives include .text, .option, .global, .p2align, .size, .globl.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -triple riscv64 -mattr=+c -filetype obj -o %t.o %s | RUN: ld.lld --emit-relocs -o %t %t.o | RUN: llvm-bolt --enable-bat --print-cfg --print-fix-riscv-calls \ | RUN:     -o %t.null %t | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include f, _start, long_tail, compressed_tail.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 65 lines, 1829 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK-LABEL, CHECK, CHECK-NEXT and samples expectations such as: CHECK-LABEL: Binary Function "_start" after building cfg {; CHECK:      auipc ra, f; CHECK-NEXT: jalr -0x4(ra) # Offset: 4; CHECK-NEXT: jal f # Offset: 8

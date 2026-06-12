# Research: sources/llvm-project/bolt/test/AArch64/print-sorted-by-order.s

## Purpose
- Check that --print-sorted-by-order=<ascending/descending> option works properly in llvm-bolt
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: bar, foo.
- Assembler directives include .text, .align, .global, .type.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown %s -o %t.o | RUN: %clang %cflags -fPIC -pie %t.o -o %t.exe -nostdlib -Wl,-q | RUN: link_fdata %s %t.o %t.fdata | RUN: llvm-bolt %t.exe -o %t.bolt --print-sorted-by=all --print-sorted-by-order=ascending \ | RUN:   --data %t.fdata | FileCheck %s -check-prefix=CHECK-ASCEND | ... (7 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include bar, foo.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, link_fdata.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 31 lines, 998 bytes.
- RUN directives: 7.
- FileCheck coverage uses CHECK-ASCEND, CHECK-ASCEND-NEXT, CHECK-DESCEND, CHECK-DESCEND-NEXT and samples expectations such as: CHECK-ASCEND: BOLT-INFO: top functions sorted by dyno stats are:; CHECK-ASCEND-NEXT: bar; CHECK-ASCEND-NEXT: foo; CHECK-DESCEND: BOLT-INFO: top functions sorted by dyno stats are:

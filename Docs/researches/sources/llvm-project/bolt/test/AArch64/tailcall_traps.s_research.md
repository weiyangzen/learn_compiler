# Research: sources/llvm-project/bolt/test/AArch64/tailcall_traps.s

## Purpose
- Tests the peephole that adds trap instructions following indirect tail calls.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, foo, bar.
- Assembler directives include .text, .align, .global, .type, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown \ | RUN:   %s -o %t.o | RUN: %clang %cflags %t.o -o %t.exe -Wl,-q | RUN: llvm-bolt %t.exe -o %t.bolt --peepholes=tailcall-traps \ | RUN:   --print-peepholes --funcs=foo,bar 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start, foo, bar.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Control-flow layout expectations are sensitive to BOLT pass ordering and profile interpretation.

## Test/Build Signals
- Source size: 37 lines, 817 bytes.
- RUN directives: 5.
- FileCheck coverage uses CHECK, CHECK-NEXT and samples expectations such as: CHECK:  Binary Function "foo"; CHECK:        br     x0  # TAILCALL; CHECK-NEXT:   brk    #0x1; CHECK:  End of Function "foo"
- Instruction mix signal: b (1).

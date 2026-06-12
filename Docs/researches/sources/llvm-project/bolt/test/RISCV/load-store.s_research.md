# Research: sources/llvm-project/bolt/test/RISCV/load-store.s

## Purpose
- FDATA: 1 _start #_start# 1
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start.
- Assembler directives include .globl, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -o %t %s | RUN: link_fdata --no-lbr %s %t %t.fdata | RUN: llvm-bolt %t -o %t.null --data=%t.fdata --dyno-stats | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, link_fdata.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 16 lines, 506 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: BOLT-INFO: program-wide dynostats after all optimizations before SCTC and FOP (no change):; CHECK: 3000 : executed instructions; CHECK: 1000 : executed load instructions; CHECK: 1000 : executed store instructions

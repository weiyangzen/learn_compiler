# Research: sources/llvm-project/bolt/test/RISCV/dynamic-link.s

## Purpose
- / Check BOLT's handling of a non-PIE, dynamically linked binary on / RISC-V. On RV32 BOLT currently only supports statically linked, / non-PIE binaries, so the input must be rejected with a clear error. / On RV64 the same input is supported and BOLT must not emit the RV32
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, foo.
- Assembler directives include .text, .globl, .p2align, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: split-file %s %t.dir | RUN: llvm-mc -triple riscv32 -filetype=obj -o %t.dir/main32.o %t.dir/main.s | RUN: llvm-mc -triple riscv32 -filetype=obj -o %t.dir/lib32.o %t.dir/lib.s | RUN: ld.lld -shared -soname libfoo.so -o %t.dir/libfoo32.so %t.dir/lib32.o | RUN: ld.lld --no-pie -dynamic-linker /lib/ld.so.1 \ | ... (15 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _start, foo.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, llvm-bolt, FileCheck, split-file, not.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 47 lines, 1649 bytes.
- RUN directives: 15.
- No local CHECK directives were found.

# Research: sources/llvm-project/bolt/test/AArch64/skip-non-vfuncptr-reloc-in-relative-vtable.s

## Purpose
- Test the fix that BOLT should skip special handling of any non-virtual function pointer relocations in relative vtable.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: foo, .Lfunc_end0, _fake_rtti_data, _ZTV3gooE.
- Assembler directives include .text, .p2align, .type, .cfi_startproc, .Lfunc_end0:, .size, .cfi_endproc, .section, .ascii, .word.
- Section references include .rodata.cst16._fake_rtti_data, .rodata.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-gnu %s -o %t.o | RUN: %clang %cxxflags -fuse-ld=lld %t.o -o %t.so -Wl,-q | RUN: llvm-bolt %t.so -o %t.bolted.so
- The fixture-level code/data symbols that BOLT is expected to discover include foo, .Lfunc_end0, _fake_rtti_data, _ZTV3gooE.

## Dependencies
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt.
- Requires LLD-specific linking behavior in the test pipeline.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 35 lines, 855 bytes.
- RUN directives: 3.
- No local CHECK directives were found.

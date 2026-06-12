# Research: sources/llvm-project/bolt/test/AArch64/test-indirect-branch.s

## Purpose
- Test how BOLT handles indirect branch sequence of instructions in AArch64MCPlus builder. clang-format off Pattern 1: there is no shift amount after the 'add' instruction.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _start, test1, test1_0, test1_1, test1_2, test2, test2_0, test2_1, test_braa, test_brab, test_braaz, test_brabz, datatable, jump_table.
- Assembler directives include .section, .align, .globl, .type, .size, .skip, .word, .hword.
- Section references include .text, .rodata.

## Control Flow
- The lit flow is driven by RUN lines: RUN: llvm-mc -filetype=obj -triple aarch64-unknown-unknown -mattr=+pauth %s -o %t.o | RUN: %clang %cflags --target=aarch64-unknown-linux %t.o -o %t.exe -Wl,-q | RUN: llvm-bolt %t.exe -o %t.bolt --print-cfg --debug-only=mcplus -v=1 2>&1 \ | RUN:   | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _start, test1, test1_0, test1_1, test1_2, test2, test2_0, test2_1, test_braa, test_brab, test_braaz, test_brabz.

## Dependencies
- Lit constraints: REQUIRES: system-linux, asserts.
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck.
- The test is Linux-specific through lit `system-linux` gating.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 112 lines, 2472 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: BOLT-DEBUG: failed to match indirect branch: ShiftVAL != 2; CHECK: BOLT-DEBUG: failed to match indirect branch: nop/adr instead of adrp/add
- Feature gates observed: REQUIRES: system-linux, asserts.

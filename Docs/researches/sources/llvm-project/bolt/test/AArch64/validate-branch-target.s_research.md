# Research: sources/llvm-project/bolt/test/AArch64/validate-branch-target.s

## Purpose
- Test that BOLT errs when detecting the target of a direct call/branch is a invalid instruction
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: internal_corrupt, constant_island_0, external_corrupt, external_func, constant_island_1.
- Assembler directives include .globl, .type, .word, .size.

## Control Flow
- The lit flow is driven by RUN lines: RUN: rm -rf %t && mkdir -p %t && cd %t | RUN: llvm-mc -filetype=obj -triple aarch64-unknown-linux %s -o main.o | RUN: %clang %cflags %t/main.o -o main.exe -Wl,-q | RUN: llvm-bolt %t/main.exe -o %t/main.exe.bolt -lite=0 2>&1 | FileCheck %s --check-prefix=CHECK-TARGETS
- The fixture-level code/data symbols that BOLT is expected to discover include internal_corrupt, constant_island_0, external_corrupt, external_func, constant_island_1.

## Dependencies
- Lit constraints: REQUIRES: system-linux.
- Tools/macros visible in RUN lines: llvm-mc, clang, %clang, llvm-bolt, FileCheck, rm, mkdir, cd.
- The test is Linux-specific through lit `system-linux` gating.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 36 lines, 1426 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK-TARGETS and samples expectations such as: CHECK-TARGETS: BOLT-WARNING: corrupted control flow detected in function external_corrupt: an external branch/call targets an invalid instruction in function external_func at address 0x{{[0-9a-f]+}}; ignoring both functions; CHECK-TARGETS: BOLT-WARNING: corrupted control flow detected in function internal_corrupt: an internal branch/call targets an invalid instruction at address 0x{{[0-9a-f]+}}; ignoring this function
- Feature gates observed: REQUIRES: system-linux.
- Instruction mix signal: b (2).

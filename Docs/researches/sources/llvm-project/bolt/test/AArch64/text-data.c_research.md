# Research: sources/llvm-project/bolt/test/AArch64/text-data.c

## Purpose
- This test checks that the data object located in text section is properly emitted in the new section.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: exit, void, exitOk, main.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags %s -o %t.exe -Wl,-q,-z,undefs | RUN: llvm-bolt %t.exe -o %t.bolt --lite=0 --use-old-text=0 | RUN: llvm-objdump -j .text -d --disassemble-symbols=arr %t.bolt | \ | RUN:   FileCheck %s

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-objdump.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 22 lines, 532 bytes.
- RUN directives: 4.
- FileCheck coverage uses CHECK and samples expectations such as: CHECK: {{.*}} <arr>:

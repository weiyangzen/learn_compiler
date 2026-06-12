# Research: sources/llvm-project/bolt/test/AArch64/validate-secondary-entry-point.s

## Purpose
- This test is to verify that BOLT won't take a label pointing to constant island as a secondary entry point. This could happen when function doesn't have ELF size set if it is from assembly code, or a constant island is referenced by another function discovered during relocation processing.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _foo, _start, _random_consts, _bar, global.
- Assembler directives include .text, .global, .type, .balign, .long, .reloc.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: split-file %s %t | RUN: %clang %cflags -pie %t/tt.asm -o %t.so \ | RUN:   -Wl,-q -Wl,--init=_foo -Wl,--fini=_foo | RUN: llvm-bolt %t.so -o %t.bolt.so --print-cfg 2>&1 | FileCheck %s | RUN: %clang %cflags -ffunction-sections -shared %t/tt.c %t/ss.c -o %tt.so \ | ... (8 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include _foo, _start, _random_consts, _bar, global.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, split-file.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 73 lines, 1614 bytes.
- RUN directives: 8.
- FileCheck coverage uses CHECK-NOT, CHECK and samples expectations such as: CHECK-NOT: BOLT-WARNING: reference in the middle of instruction detected \; CHECK-NOT:   function _start at offset 0x{{[0-9a-f]+}}; CHECK: Binary Function "_start" after building cfg
- Instruction mix signal: b (1).

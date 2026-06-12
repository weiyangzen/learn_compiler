# Research: sources/llvm-project/bolt/test/RISCV/validate-secondary-entry-point.s

## Purpose
- This test is to verify that BOLT won't take a label pointing to constant island as a secondary entry point (function `_start` doesn't have ELF size set originally) and the function won't otherwise be mistaken as non-simple.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _foo, _start, _random_consts, _bar.
- Assembler directives include .text, .global, .type, .balign, .long, .reloc.
- Relocation tokens present: R_RISCV_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -pie %s -o %t.so -Wl,-q -Wl,--init=_foo -Wl,--fini=_foo | RUN: llvm-bolt %t.so -o %t.bolt.so --print-cfg 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include _foo, _start, _random_consts, _bar.

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 34 lines, 881 bytes.
- RUN directives: 2.
- FileCheck coverage uses CHECK-NOT, CHECK and samples expectations such as: CHECK-NOT: BOLT-WARNING: reference in the middle of instruction detected \; CHECK-NOT:   function _start at offset 0x{{[0-9a-f]+}}; CHECK: Binary Function "_start" after building cfg
- Instruction mix signal: j (1).

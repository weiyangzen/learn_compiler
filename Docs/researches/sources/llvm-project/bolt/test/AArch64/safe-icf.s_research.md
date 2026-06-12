# Research: sources/llvm-project/bolt/test/AArch64/safe-icf.s

## Purpose
- Test BOLT can do safe ICF for AArch64.
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: foo, bar, random, funcptr, _ZTVxx.
- Assembler directives include .text, .global, .type, .reloc, .data, .balign, .xword, .section, .size.
- Section references include .rodata.
- Relocation tokens present: R_AARCH64_NONE.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags -x assembler-with-cpp %s -o %t1.so -Wl,-q \ | RUN:    -Wl,-z,notext -DREF_BY_NON_CONTROL_FLOW_INSTR | RUN: %clang %cflags -x assembler-with-cpp %s -o %t2.so -Wl,-q \ | RUN:    -Wl,-z,notext -DREF_IN_RW_DATA_SEC | RUN: %clang %cflags -x assembler-with-cpp %s -o %t3.so -Wl,-q \ | ... (18 RUN directives total)
- The fixture-level code/data symbols that BOLT is expected to discover include foo, bar, random, funcptr, _ZTVxx.

## Dependencies
- Lit constraints: REQUIRES: system-linux,asserts.
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, not.
- The test is Linux-specific through lit `system-linux` gating.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.

## Test/Build Signals
- Source size: 73 lines, 2006 bytes.
- RUN directives: 18.
- No local CHECK directives were found.
- Feature gates observed: REQUIRES: system-linux,asserts.

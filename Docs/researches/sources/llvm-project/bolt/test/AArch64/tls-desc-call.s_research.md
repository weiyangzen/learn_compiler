# Research: sources/llvm-project/bolt/test/AArch64/tls-desc-call.s

## Purpose
- Verify that R_AARCH64_TLSDESC_CALL relocations are ignored
- In this subset it represents `AArch64 BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: get_tls_var, tls_var.
- Assembler directives include .text, .globl, .p2align, .type, .cfi_startproc, .tlsdesccall, .size, .cfi_endproc, .section, .word.
- Section references include .tdata.
- Relocation tokens present: R_AARCH64_TLSDESC_CALL, R_EL0.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags %s -o %t.so -fPIC -shared -Wl,-q | RUN: llvm-bolt %t.so -o %t.bolt --debug-only=bolt 2>&1 | FileCheck %s
- The fixture-level code/data symbols that BOLT is expected to discover include get_tls_var, tls_var.

## Dependencies
- Lit constraints: REQUIRES: asserts.
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck.

## Integration Points
- Belongs to AArch64 BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Touches BOLT relocation handling paths and object-format printing/rewriting logic.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- Relocation assertions are sensitive to linker relaxation, code model, PIE mode, and target-specific relocation naming.
- TLS relocation behavior differs across linkers, shared-library mode, and target ABI details.

## Test/Build Signals
- Source size: 35 lines, 785 bytes.
- RUN directives: 2.
- FileCheck coverage uses CHECK-NOT and samples expectations such as: CHECK-NOT: Relocation {{.*}} R_AARCH64_TLSDESC_CALL
- Feature gates observed: REQUIRES: asserts.

# Research: sources/llvm-project/lld/test/ELF/arm-thunk-reuse.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks reuse and naming of ARM branch thunks across multiple far branches. Local explanatory comments add this context: We create a thunk for dest. The first instruction can reuse the thunk but the second can't.

## Important APIs and Data Structures

- Lit commands: 12 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `rm`.
- Check surface: prefixes/pattern families `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK-EB`, `CHECK-EB-NEXT`, `CHECK-LE`, `CHECK-LE-NEXT`.
- Assembly surface: symbols `_start`; sections `.text_high`, `.text_low`, `.text_mid`; directives `globl`, `section`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `rm`; notable options `--arm-add-build-attributes`, `--be8`, `--check-prefix=CHECK-EB`, `--check-prefix=CHECK-LE`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--triple=armv7a-none-linux-gnueabi`, `--triple=armv7eb-a-none-eabi`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF; ARM thunk/veneer creation and branch-range relaxation code. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Thunk and veneer regressions are sensitive to address arithmetic, branch encoding reach, and repeated layout-pass convergence. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 12 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

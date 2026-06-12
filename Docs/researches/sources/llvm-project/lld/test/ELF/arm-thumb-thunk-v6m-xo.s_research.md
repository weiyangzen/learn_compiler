# Research: sources/llvm-project/lld/test/ELF/arm-thumb-thunk-v6m-xo.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks ARMv6-M execute-only Thumb thunks and the relocations left in executable-only text.

## Important APIs and Data Structures

- Lit commands: 6 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `split-file`, `rm`, `cat`.
- Check surface: prefixes/pattern families `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `CHECK-PI`.
- Assembly surface: symbols `_start`, `far`; sections `.text_high`, `.text_low`; directives `balign`, `globl`, `section`, `syntax`, `thumb`, `type`.
- Relocation/API surface: `R_ARM_THM_CALL`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Expected-failure invocations are wrapped in `not` and checked for precise diagnostics. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `split-file`, `rm`, `cat`; notable options `--check-prefix=CHECK-PI`, `--no-print-imm-hex`, `--no-rosegment`, `--no-show-raw-insn`, `--pie`, `--script`, `--triple=armv6m-none-eabi`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF; ARM thunk/veneer creation and branch-range relaxation code. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Thunk and veneer regressions are sensitive to address arithmetic, branch encoding reach, and repeated layout-pass convergence. Relocation-specific expectations must continue to match `R_ARM_THM_CALL`. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 6 RUN command line(s) from this file. At least one command is expected to fail and have its diagnostic checked. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

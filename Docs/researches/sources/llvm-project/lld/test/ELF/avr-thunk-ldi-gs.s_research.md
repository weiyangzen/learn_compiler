# Research: sources/llvm-project/lld/test/ELF/avr-thunk-ldi-gs.s

## Purpose

This is an lld ELF lit assembly test for AVR ELF. It checks AVR thunk generation for LDI GS relocations that reference far program-memory symbols.

## Important APIs and Data Structures

- Lit commands: 4 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Check surface: prefixes/pattern families `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-NOT`.
- Assembly surface: symbols `__init`; sections `.LDI`; directives `globl`, `section`.
- Relocation/API surface: `R_AVR_HI8_LDI_GS`, `R_AVR_LO8_LDI_GS`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; notable options `--defsym=a=0x1fffe`, `--defsym=b=0x20000`, `--mcpu=atmega2560`, `--no-show-raw-insn`, `--print-imm-hex`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AVR ELF; ARM thunk/veneer creation and branch-range relaxation code. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Thunk and veneer regressions are sensitive to address arithmetic, branch encoding reach, and repeated layout-pass convergence. AVR relocation checks are encoding-sensitive and can fail from small changes in instruction relaxation or flag propagation. Relocation-specific expectations must continue to match `R_AVR_HI8_LDI_GS`, `R_AVR_LO8_LDI_GS`. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 4 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

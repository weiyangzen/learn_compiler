# Research: sources/llvm-project/lld/test/ELF/arm-thunk-linkerscript-sort.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks that linker-script sorting interacts correctly with ARM thunk sections.

## Important APIs and Data Structures

- Lit commands: 7 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`, `echo`.
- Check surface: prefixes/pattern families `CHECK2`, `CHECK2-NEXT`, `CHECK1`, `CHECK1-NEXT`.
- Assembly surface: symbols `_start`, `tfunc`; sections `.text.00`, `.text.\suff\()`; directives `balign`, `globl`, `section`, `syntax`, `thumb`, `type`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`, `echo`; notable options `--check-prefix=CHECK1`, `--check-prefix=CHECK2`, `--script`, `--start-address=0x100000`, `--start-address=0x1000004`, `--stop-address=0x100000e`, `--stop-address=0x100008`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF; ARM thunk/veneer creation and branch-range relaxation code; linker-script parsing, output-section placement, and symbol assignment. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Thunk and veneer regressions are sensitive to address arithmetic, branch encoding reach, and repeated layout-pass convergence. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 7 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

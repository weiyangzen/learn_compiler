# Research: sources/llvm-project/lld/test/ELF/comdat-discarded-ppc64.s

## Purpose

This is an lld ELF lit assembly test for PowerPC64 ELF. It checks PPC64 relocation behavior involving discarded COMDAT sections. Local explanatory comments add this context: clang/gcc PPC64 may emit a .rela.toc which references a switch table in a discarded .rodata/.text section. The .toc and the .rela.toc are incorrectly

## Important APIs and Data Structures

- Lit commands: 3 RUN line(s), using `llvm-mc`, `ld.lld`, `not`, `cat`.
- Check surface: prefixes/pattern families `L0`.
- Assembly surface: symbols `foo`; sections `.text.foo`, `.toc`; directives `globl`, `quad`, `section`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `not`, `cat`; notable options `--fatal-warnings`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for PowerPC64 ELF; COMDAT group selection and discarded-section relocation handling. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

COMDAT tests are sensitive to group selection, lazy archive extraction, and relocations that mention discarded sections. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 3 RUN command line(s) from this file. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

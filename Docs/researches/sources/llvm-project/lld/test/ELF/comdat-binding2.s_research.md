# Research: sources/llvm-project/lld/test/ELF/comdat-binding2.s

## Purpose

This is an lld ELF lit assembly test for ELF. It checks a second COMDAT binding scenario involving C++-style guard and object symbols. Local explanatory comments add this context: Test we don't report duplicate definition errors when mixing Clang STB_WEAK and GCC STB_GNU_UNIQUE symbols.

## Important APIs and Data Structures

- Lit commands: 7 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`, `cat`.
- Check surface: prefixes/pattern families `WEAK`, `UNIQUE`.
- Assembly surface: symbols `_ZGVN1BIiE1aE`, `_ZN1BIiE1aE`; sections `.bss._ZGVN1BIiE1aE`, `.bss._ZN1BIiE1aE`; directives `quad`, `section`, `type`, `weak`, `zero`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`, `cat`; notable options `--check-prefix=UNIQUE`, `--check-prefix=WEAK`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ELF; COMDAT group selection and discarded-section relocation handling. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

COMDAT tests are sensitive to group selection, lazy archive extraction, and relocations that mention discarded sections. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 7 RUN command line(s) from this file. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

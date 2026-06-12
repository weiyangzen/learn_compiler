# Research: sources/llvm-project/lld/test/ELF/comdat-discarded-gdb-index.s

## Purpose

This is an lld ELF lit assembly test for ELF. It checks `.gdb_index` references to discarded COMDAT content. Local explanatory comments add this context: .debug_info has a relocation to .text.foo . The second %t.o is discarded. Check we don't error on the relocation.

## Important APIs and Data Structures

- Lit commands: 2 RUN line(s), using `llvm-mc`, `ld.lld`, `cat`.
- Check surface: prefixes/pattern families `CHECK`, `CHECK-NEXT`.
- Assembly surface: symbols `foo`; sections `.debug_abbrev`, `.debug_gnu_pubnames`, `.debug_info`, `.text.foo`; directives `byte`, `globl`, `long`, `quad`, `section`, `short`.
- Relocation/API surface: `R_X86_64_64`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `cat`; notable options `--gdb-index`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ELF; COMDAT group selection and discarded-section relocation handling. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

COMDAT tests are sensitive to group selection, lazy archive extraction, and relocations that mention discarded sections. Relocation-specific expectations must continue to match `R_X86_64_64`. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 2 RUN command line(s) from this file. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

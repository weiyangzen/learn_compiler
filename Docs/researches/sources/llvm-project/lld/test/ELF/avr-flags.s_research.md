# Research: sources/llvm-project/lld/test/ELF/avr-flags.s

## Purpose

This is an lld ELF lit assembly test for AVR ELF. It checks AVR ELF header flags and architecture/link-relax metadata propagation.

## Important APIs and Data Structures

- Lit commands: 7 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- Check surface: prefixes/pattern families `ERR`, `V5`, `XMEGA3`.
- Assembly surface: symbols none directly named; sections none directly named; directives none directly named.
- Relocation/API surface: `R_ARCH_AVR5`, `R_ARCH_XMEGA3`, `R_LINKRELAX_PREPARED`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Expected-failure invocations are wrapped in `not` and checked for precise diagnostics. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`; notable options `--check-prefix`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AVR ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

AVR relocation checks are encoding-sensitive and can fail from small changes in instruction relaxation or flag propagation. Relocation-specific expectations must continue to match `R_ARCH_AVR5`, `R_ARCH_XMEGA3`, `R_LINKRELAX_PREPARED`. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 7 RUN command line(s) from this file. At least one command is expected to fail and have its diagnostic checked. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

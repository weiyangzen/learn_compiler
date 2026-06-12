# Research: sources/llvm-project/lld/test/ELF/bp-section-orderer.s

## Purpose

This is an lld ELF lit assembly test for AArch64 ELF. It checks the basic-block section orderer using profile edges, aliases, and ordered output verification. Local explanatory comments add this context: Check for incompatible cases Num Traces

## Important APIs and Data Structures

- Lit commands: 27 RUN line(s), using `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `llvm-nm`, `rm`.
- Check surface: prefixes/pattern families `NOTE`, `BP-STARTUP-CALLGRAPH-ERR`, `BP-COMPRESSION-CALLGRAPH-ERR`, `BP-SECTION-CALLGRAPH-ERR`, `BP-STARTUP-ERR`, `BP-STARTUP-COMPRESSION-ERR`, `BP-SECTION-LAYOUT-ERR`, `BP-SECTION-MATCH-ERR`, `BP-SECTION-EQ-ERR`, `BP-SECTION-GLOB-ERR`, and 20 more.
- Assembly surface: symbols `A`, `B`, `C`, `D`, `E`, `F`, `G`, `L1`, `_start`, `d1`, and 11 more; sections `".note.GNU-stack"`, `.bss.g1`, `.data.d1`, `.data.d2`, `.data.d3`, `.data.d4`, `.rodata.s1`, `.rodata.s2`, `.rodata.s3`, `.rodata.s4`, and 12 more; directives `globl`, `p2align`, `section`, `size`, `type`, `word`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Expected-failure invocations are wrapped in `not` and checked for precise diagnostics. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `llvm-nm`, `rm`; notable options `--bp-compression-sort`, `--bp-compression-sort-section`, `--bp-compression-sort-section=.text*'`, `--bp-compression-sort-section=.text*=0=0=0'`, `--bp-compression-sort-section=.text*=0=x'`, `--bp-compression-sort-section=.text*=x'`, `--bp-compression-sort-section=['`, `--bp-compression-sort-startup-functions`, and 39 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AArch64 ELF; basic block sections, section ordering, and ICF-related layout. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Section-ordering tests can regress through tie-breaking, synthetic-section insertion, or changes in profile parsing. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 27 RUN command line(s) from this file. At least one command is expected to fail and have its diagnostic checked. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

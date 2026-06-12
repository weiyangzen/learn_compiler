# Research: sources/llvm-project/lld/test/ELF/bp-section-orderer-cold.s

## Purpose

This is an lld ELF lit assembly test for AArch64 ELF. It checks basic-block section ordering with cold split sections and profile-directed ordering input. Local explanatory comments add this context: Simple glob: all .text* sections in one group. Deprecated --bp-compression-sort=function still works.

## Important APIs and Data Structures

- Lit commands: 42 RUN line(s), using `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `llvm-nm`, `rm`, `cat`.
- Check surface: prefixes/pattern families `SIMPLE`, `LEGACY-FUNCTION`, `LAYOUT`, `LAYOUT-ORDER`, `MATCH`, `MATCH-ORDER`, `MATCH-TIE`, `LAYOUT-TIE`, `LAYOUT-TIE-ORDER`, `STARTUP`, and 1 more.
- Assembly surface: symbols `cold1`, `cold2`, `cold_split1`, `hot1`, `hot2`, `hot3`, `main`; sections `".note.GNU-stack"`, `.text.hot1`, `.text.hot2`, `.text.hot3`, `.text.main`, `.text.split.cold_split1`, `.text.unlikely.cold1`, `.text.unlikely.cold2`; directives `globl`, `section`, `size`, `type`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `llvm-nm`, `rm`, `cat`; notable options `--bp-compression-sort-section=".text*"`, `--bp-compression-sort-section=".text*=0"`, `--bp-compression-sort-section=".text*=0=0"`, `--bp-compression-sort-section=".text*=0=1"`, `--bp-compression-sort-section=".text*=1"`, `--bp-compression-sort-section=".text.split*=0=2"`, `--bp-compression-sort-section=".text.split*=2"`, `--bp-compression-sort-section=".text.split*=2=1"`, and 20 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AArch64 ELF; basic block sections, section ordering, and ICF-related layout. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Section-ordering tests can regress through tie-breaking, synthetic-section insertion, or changes in profile parsing. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 42 RUN command line(s) from this file. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

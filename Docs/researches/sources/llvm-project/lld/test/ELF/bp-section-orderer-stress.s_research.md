# Research: sources/llvm-project/lld/test/ELF/bp-section-orderer-stress.s

## Purpose

This is an lld ELF lit assembly test for AArch64 ELF. It stress-tests the basic-block section orderer with many generated symbols or edges. Local explanatory comments add this context: Generate a large test case and check that the output is deterministic. Weight

## Important APIs and Data Structures

- Lit commands: 6 RUN line(s), using `llvm-mc`, `ld.lld`, `rm`.
- Check surface: prefixes/pattern families none directly named.
- Assembly surface: symbols `_start`; sections `data`, `text`; directives `data`, `globl`, `text`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `rm`; notable options `--bp-compression-sort-startup-functions`, `--bp-compression-sort=both`, `--bp-startup-sort=function`, `--icf=all`, `--irpgo-profile=%t.profdata`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AArch64 ELF; basic block sections, section ordering, and ICF-related layout. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Section-ordering tests can regress through tie-breaking, synthetic-section insertion, or changes in profile parsing. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 6 RUN command line(s) from this file. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

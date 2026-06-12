# Research: sources/llvm-project/lld/test/ELF/cgprofile-txt.s

## Purpose

This is an lld ELF lit assembly test for ELF. It checks text-format call-graph profile parsing and its impact on section ordering. Local explanatory comments add this context: --call-graph-profile-sort=cdsort is the default.

## Important APIs and Data Structures

- Lit commands: 31 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`, `echo`.
- Check surface: prefixes/pattern families `UNKNOWN`, `D`, `C`, `B`, `A`, `TS`, `PP`, `QC`, `GB`, `CHECK`, and 5 more.
- Assembly surface: symbols `A`, `B`, `C`, `GB`, `PP`, `QC`, `TS`, `_init`, `_init2`; sections `.init`, `.other`, `.ponies`, `.text.A`, `.text.B`, `.text.C`, `.text.D`, `.text.TooManyPreds`, `.text.TooManyPreds0`, `.text.TooManyPreds1`, and 9 more; directives `globl`, `section`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Expected-failure invocations are wrapped in `not` and checked for precise diagnostics. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`, `echo`; notable options `--call-graph-ordering-file`, `--call-graph-profile-sort`, `--call-graph-profile-sort=cdsort`, `--call-graph-profile-sort=hfsort`, `--call-graph-profile-sort=sort`, `--check-prefix=CDSORT`, `--check-prefix=NOSORT`, `--check-prefix=UNKNOWN`, and 1 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ELF; call graph profile parsing, ordering, and diagnostics. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Call-graph profile behavior is sensitive to text parser diagnostics, edge matching, and ordering interactions with ICF or order files. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 31 RUN command line(s) from this file. At least one command is expected to fail and have its diagnostic checked. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

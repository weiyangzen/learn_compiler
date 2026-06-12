# Research: sources/llvm-project/lld/test/ELF/basic-systemz.s

## Purpose

This is an lld ELF lit assembly test for SystemZ ELF. It checks a baseline SystemZ ELF output layout and disassembly. Local explanatory comments add this context: Exits with return code 55 on linux.

## Important APIs and Data Structures

- Lit commands: 3 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Check surface: prefixes/pattern families `CHECK`, `CHECK-NEXT`, `ABI`.
- Assembly surface: symbols none directly named; sections `text`; directives `text`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`; notable options `--dynamic-table`, `--file-header`, `--hash-style=sysv`, `--program-headers`, `--section-headers`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for SystemZ ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Baseline tests are broad smoke tests; unrelated ELF header or layout changes can require deliberate check updates. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 3 RUN command line(s) from this file. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

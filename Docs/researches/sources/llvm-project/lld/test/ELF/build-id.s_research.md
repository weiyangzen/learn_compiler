# Research: sources/llvm-project/lld/test/ELF/build-id.s

## Purpose

This is an lld ELF lit assembly test for ELF. It checks build-id note generation for several build-id styles and option combinations.

## Important APIs and Data Structures

- Lit commands: 37 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `llvm-readobj`, `FileCheck`, `not`.
- Check surface: prefixes/pattern families `ALIGN`, `ALIGN-NEXT`, `FAST`, `FAST-NEXT`, `MD5`, `MD5-NEXT`, `SHA1`, `SHA1-NEXT`, `UUID`, `UUID-NEXT`, and 7 more.
- Assembly surface: symbols `_start`; sections `.note.test`; directives `globl`, `quad`, `section`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `llvm-readobj`, `FileCheck`, `not`; notable options `--build-id`, `--build-id=0x12345678`, `--build-id=fast`, `--build-id=md5`, `--build-id=none`, `--build-id=sha1`, `--build-id=tree`, `--build-id=uuid`, and 10 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ELF; build-id note synthesis. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

The main risk is accidentally changing externally visible ELF layout, diagnostics, or metadata that this lit test pins down. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 37 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

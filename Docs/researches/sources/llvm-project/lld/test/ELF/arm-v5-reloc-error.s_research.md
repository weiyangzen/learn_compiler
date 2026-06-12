# Research: sources/llvm-project/lld/test/ELF/arm-v5-reloc-error.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks ARMv5 relocation diagnostics for Thumb branch encodings that are not available or are out of range.

## Important APIs and Data Structures

- Lit commands: 10 RUN line(s), using `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `rm`, `echo`, `cat`.
- Check surface: prefixes/pattern families `CHECK`.
- Assembly surface: symbols `_start`, `far`; sections `.text_high`, `.text_low`; directives `globl`, `section`, `syntax`, `thumb`, `type`.
- Relocation/API surface: `R_ARM_THM_JUMP24`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Expected-failure invocations are wrapped in `not` and checked for precise diagnostics. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `rm`, `echo`, `cat`; notable options `--arm-add-build-attributes`, `--script`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Relocation-specific expectations must continue to match `R_ARM_THM_JUMP24`. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 10 RUN command line(s) from this file. At least one command is expected to fail and have its diagnostic checked. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

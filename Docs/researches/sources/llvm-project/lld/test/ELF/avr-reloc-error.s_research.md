# Research: sources/llvm-project/lld/test/ELF/avr-reloc-error.s

## Purpose

This is an lld ELF lit assembly test for AVR ELF. It checks AVR relocation overflow diagnostics for branch and call relocation classes.

## Important APIs and Data Structures

- Lit commands: 10 RUN line(s), using `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `rm`, `cat`.
- Check surface: prefixes/pattern families `PCREL7-NOT`, `PCREL7`, `R_AVR_7_PCREL`, `PCREL13-NOT`, `PCREL13`, `R_AVR_13_PCREL`, `ABS`, `R_AVR_CALL`, `ABS-NOT`.
- Assembly surface: symbols `__start`; sections `.LDI`; directives `globl`, `section`.
- Relocation/API surface: `R_AVR_13_PCREL`, `R_AVR_7_PCREL`, `R_AVR_CALL`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Expected-failure invocations are wrapped in `not` and checked for precise diagnostics. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`, `rm`, `cat`; notable options `--check-prefix=ABS`, `--check-prefix=PCREL13`, `--check-prefix=PCREL7`, `--defsym=callee0=0x1009`, `--defsym=callee0=0x1040`, `--defsym=callee0=0x2000`, `--defsym=callee1=0x1010`, `--defsym=callee1=0x1084`, and 3 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AVR ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

AVR relocation checks are encoding-sensitive and can fail from small changes in instruction relaxation or flag propagation. Relocation-specific expectations must continue to match `R_AVR_13_PCREL`, `R_AVR_7_PCREL`, `R_AVR_CALL`. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 10 RUN command line(s) from this file. At least one command is expected to fail and have its diagnostic checked. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

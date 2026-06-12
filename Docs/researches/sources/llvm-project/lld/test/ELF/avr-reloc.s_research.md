# Research: sources/llvm-project/lld/test/ELF/avr-reloc.s

## Purpose

This is an lld ELF lit assembly test for AVR ELF. It checks AVR relocation evaluation for 8-bit, 16-bit, 32-bit, program-memory, and LDI encodings.

## Important APIs and Data Structures

- Lit commands: 11 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Check surface: prefixes/pattern families `CHECK-LABEL`, `LDI`, `CHECK`, `CHECK-NEXT`, `LDI_NEG`, `AVR-LABEL`, `SIX`, `AVR`, `AVR-NEXT`, `AVRHEX-LABEL`, and 8 more.
- Assembly surface: symbols none directly named; sections `.DATA`, `.LDI`, `.LDI_NEG`, `.LDSSTS`, `.PORT`, `.SIX`; directives `byte`, `long`, `section`, `short`.
- Relocation/API surface: `R_AVR_16`, `R_AVR_16_PM`, `R_AVR_32`, `R_AVR_6`, `R_AVR_6_ADIW`, `R_AVR_8`, `R_AVR_8_HI8`, `R_AVR_8_HLO8`, `R_AVR_8_LO8`, `R_AVR_HH8_LDI`, and 17 more.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; notable options `--check-prefixes=CHECK,AVR`, `--check-prefixes=HEX,AVRHEX`, `--check-prefixes=HEX,TINYHEX`, `--defsym=TINY=1`, `--defsym=a=0x12345678`, `--defsym=b=30`, `--defsym=c=0x15554`, `--mcpu=atmega328p`, and 2 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for AVR ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

AVR relocation checks are encoding-sensitive and can fail from small changes in instruction relaxation or flag propagation. Relocation-specific expectations must continue to match `R_AVR_16`, `R_AVR_16_PM`, `R_AVR_32`, `R_AVR_6`, `R_AVR_6_ADIW`, `R_AVR_8`, and 21 more. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 11 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

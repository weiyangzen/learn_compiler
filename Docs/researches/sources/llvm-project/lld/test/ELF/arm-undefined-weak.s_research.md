# Research: sources/llvm-project/lld/test/ELF/arm-undefined-weak.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks ARM-state relocations against undefined weak symbols and the resulting zero or no-op resolution behavior.

## Important APIs and Data Structures

- Lit commands: 3 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`.
- Check surface: prefixes/pattern families `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `CHECK-LABEL`.
- Assembly surface: symbols `_start`, `target`, `undefweak2`; sections `text`; directives `global`, `hidden`, `syntax`, `text`, `type`, `weak`, `word`.
- Relocation/API surface: `R_ARM_CALL`, `R_ARM_JUMP24`, `R_ARM_MOVT_PREL`, `R_ARM_MOVW_PREL_NC`, `R_ARM_REL32`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`; notable options `--image-base=0x10000000`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--triple=armv7a-none-linux-gnueabi`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Relocation-specific expectations must continue to match `R_ARM_CALL`, `R_ARM_JUMP24`, `R_ARM_MOVT_PREL`, `R_ARM_MOVW_PREL_NC`, `R_ARM_REL32`. Diagnostic wording is part of the test contract for negative RUN lines. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 3 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

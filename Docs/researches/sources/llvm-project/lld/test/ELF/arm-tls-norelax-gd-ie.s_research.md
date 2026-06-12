# Research: sources/llvm-project/lld/test/ELF/arm-tls-norelax-gd-ie.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks the non-relaxed ARM TLS path from global-dynamic style code toward initial-exec dynamic records.

## Important APIs and Data Structures

- Lit commands: 5 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `rm`, `cat`.
- Check surface: prefixes/pattern families `L0`, `CHECK`, `CHECK-NEXT`.
- Assembly surface: symbols `__tls_get_addr`, `func`; sections `text`; directives `globl`, `p2align`, `syntax`, `text`, `type`.
- Relocation/API surface: `R_ARM_JUMP_SLOT`, `R_ARM_TLS_DTPMOD32`, `R_ARM_TLS_DTPOFF32`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `rm`, `cat`; notable options `--dyn-relocations`, `--shared`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF; ARM TLS relocation and relaxation handling. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

TLS tests are sensitive to relaxation policy, static-vs-dynamic symbol binding, and target-specific addend calculation. Relocation-specific expectations must continue to match `R_ARM_JUMP_SLOT`, `R_ARM_TLS_DTPMOD32`, `R_ARM_TLS_DTPOFF32`. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 5 RUN command line(s) from this file. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

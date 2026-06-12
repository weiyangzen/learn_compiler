# Research: sources/llvm-project/lld/test/ELF/arm-tls-gd-nonpreemptible.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks ARM global-dynamic TLS references to non-preemptible TLS symbols and relaxation opportunities.

## Important APIs and Data Structures

- Lit commands: 6 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `cat`.
- Check surface: prefixes/pattern families `L0`, `L1`, `L2`, `L3`, `TLSSTART`, `CHECK`, `CHECK-NEXT`, `CHECK-SHARED`, `CHECK-SHARED-NEXT`.
- Assembly surface: symbols `__tls_get_addr`, `_start`, `x1`, `x2`, `x3`, `x4`; sections `.tbss`, `.tdata`, `text`; directives `globl`, `hidden`, `p2align`, `section`, `space`, `syntax`, `text`, `type`, `word`.
- Relocation/API surface: `R_ARM_TLS_GD32`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `cat`; notable options `--check-prefix=CHECK-SHARED`, `--shared`. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF; ARM TLS relocation and relaxation handling. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

TLS tests are sensitive to relaxation policy, static-vs-dynamic symbol binding, and target-specific addend calculation. Relocation-specific expectations must continue to match `R_ARM_TLS_GD32`. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 6 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

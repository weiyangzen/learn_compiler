# Research: sources/llvm-project/lld/test/ELF/bsymbolic.s

## Purpose

This is an lld ELF lit assembly test for ELF. It checks `-Bsymbolic` binding, PLT/GOT decisions, and relocation behavior for defined and preemptible symbols. Local explanatory comments add this context: -Bsymbolic-non-weak-functions makes all STB_GLOBAL STT_FUNC definitions non-preemptible. -Bsymbolic-functions makes all STT_FUNC definitions non-preemptible.

## Important APIs and Data Structures

- Lit commands: 28 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readobj`, `FileCheck`, `not`, `split-file`, `rm`.
- Check surface: prefixes/pattern families `REL_DEF`, `REL_DEF-NEXT`, `ASM_DEF`, `ASM_DEF-NEXT`, `REL_GFUN`, `REL_GFUN-NEXT`, `ASM_GFUN`, `ASM_GFUN-NEXT`, `REL_FUN`, `REL_FUN-NEXT`, and 10 more.
- Assembly surface: symbols `_start`, `data_default`, `data_hidden`, `data_protected`, `data_weak_default`, `default`, `ext_default`, `hidden`, `protected`, `weak_default`; sections `data`; directives `data`, `globl`, `hidden`, `protected`, `quad`, `type`, `weak`.
- Relocation/API surface: `R_X86_64_64`, `R_X86_64_JUMP_SLOT`, `R_X86_64_RELATIVE`.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readobj`, `FileCheck`, `not`, `split-file`, `rm`; notable options `--check-prefix=ASM_ALL`, `--check-prefix=ASM_DEF`, `--check-prefix=ASM_FUN`, `--check-prefix=ASM_GALL`, `--check-prefix=ASM_GFUN`, `--check-prefix=REL_ALL`, `--check-prefix=REL_DEF`, `--check-prefix=REL_FUN`, and 2 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ELF. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Symbol preemptibility and PLT canonicalization can change dynamic relocation shape and symbol values. Relocation-specific expectations must continue to match `R_X86_64_64`, `R_X86_64_JUMP_SLOT`, `R_X86_64_RELATIVE`. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 28 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. ELF headers, symbols, relocations, dynamic entries, or program headers are inspected. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

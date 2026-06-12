# Research: sources/llvm-project/lld/test/ELF/arm-thunk-multipass-plt.s

## Purpose

This is an lld ELF lit assembly test for ARM/Thumb ELF. It checks multi-pass ARM thunk generation when PLT entries and preemptible calls are introduced during linking.

## Important APIs and Data Structures

- Lit commands: 10 RUN line(s), using `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `cat`.
- Check surface: prefixes/pattern families `CHECK`, `CHECK-NEXT`, `CHECK-CALL`, `CHECK-PLT`, `CHECK-PLT-EMPTY`, `CHECK-PLT-NEXT`.
- Assembly surface: symbols `needsplt`, `preemptible`, `preemptible2`; sections `.text.01`, `.text.02`, `.text.03`, `.text.04`, `.text.05`, `.text.06`, `.text.07`, `.text.08`, `.text.10`, `.text.11`; directives `balign`, `globl`, `section`, `space`, `thumb`, `type`.
- Relocation/API surface: none directly named.

## Control Flow

The RUN pipeline assembles this source, or split fragments from it, into temporary object files with `llvm-mc`. `ld.lld` links those inputs with the options under test, sometimes producing executable, shared, or relocatable output. Inspection tools then dump disassembly, symbols, relocations, dynamic tags, program headers, or section layout. `FileCheck` prefixes compare those dumps against the expected encodings, ordering, warnings, or metadata. The assembly body defines the local symbols, sections, padding, and relocation uses needed to force the scenario, while the check lines validate the final linker-visible behavior rather than executing the produced binary.

## Dependencies

This test depends on lit tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`, `cat`; notable options `--check-prefix=CHECK-CALL`, `--check-prefix=CHECK-PLT`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--shared`, `--start-address=0x70000c`, `--start-address=0x80000c`, `--start-address=0xd00020`, and 5 more. It also depends on target assembly syntax accepted by `llvm-mc`, lld's ELF driver semantics, and stable text output from the LLVM inspection tools used in the RUN lines.

## Integration Points

The file integrates with the lld ELF lit suite for ARM/Thumb ELF; ARM thunk/veneer creation and branch-range relaxation code; PLT/GOT and dynamic relocation emission. Within the test suite it serves as a regression guard for the exact command sequence in its RUN lines and for the specific symbols, relocations, dynamic tags, section layout, or diagnostics named by its checks.

## Risks

Thunk and veneer regressions are sensitive to address arithmetic, branch encoding reach, and repeated layout-pass convergence. Because the expected output is textual, legitimate formatting changes in LLVM tools may also require coordinated FileCheck updates even when binary behavior is unchanged.

## Test/Build Signals

`llvm-lit` executes 10 RUN command line(s) from this file. Disassembly output is a primary pass/fail signal. FileCheck patterns lock down the expected observable output. A healthy result is that all RUN lines complete with the expected success or failure status and every FileCheck prefix in this source matches exactly.

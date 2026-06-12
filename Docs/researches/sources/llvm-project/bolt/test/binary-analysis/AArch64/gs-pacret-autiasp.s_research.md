# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pacret-autiasp.s

## Purpose

`sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pacret-autiasp.s` is a large AArch64 pointer-authentication return scanner fixture that enumerates protected, unprotected, clobbered, tail-called, and non-x30 return cases under PAC-ret code generation. It is a AArch64 binary-analysis assembly test with 973 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `f1`, `f_intermediate_overwrite1`, `f_intermediate_overwrite2`, `f_intermediate_read`, `f_intermediate_overwrite3`, `f_nonx30_ret`, `f_nonx30_ret_ok`, `f_detect_clobbered_x30_passed_to_other`, and 44 more.
- Local labels and CFG anchors: `f1`, `f_intermediate_overwrite1`, `f_intermediate_overwrite2`, `f_intermediate_read`, `f_intermediate_overwrite3`, `f_nonx30_ret`, `f_nonx30_ret_ok`, `f_detect_clobbered_x30_passed_to_other`, and 46 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--scanners=ptrauth-pac-ret`.

## Control Flow

The lit flow compiles the AArch64 assembly fixture, usually with pointer-authentication architecture flags, then runs `llvm-bolt-binary-analysis` with scanner options such as `--scanners=ptrauth-pac-ret`. The assembly labels define small positive and negative dataflow examples; FileCheck assertions match scanner findings, safe functions, and diagnostic detail. The source contains 2 RUN directive(s) and 279 CHECK assertion(s).

## Dependencies

LLVM lit, FileCheck, clang targeting AArch64 with pointer-authentication architecture flags, and llvm-bolt-binary-analysis. Tools observed in RUN lines: `clang`, `llvm-bolt-binary-analysis`, `FileCheck`.

## Integration Points

Integrates with BOLT binary-analysis scanner coverage. The labels are intentionally named to make scanner output deterministic, and the checks tie assembly dataflow cases to emitted security diagnostics.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures; small instruction scheduling or register-dataflow changes may change scanner findings.

## Test/Build Signals

Primary signals are successful execution of 2 RUN directive(s) and FileCheck matches such as:
- `GS-PAUTH: non-protected ret found in function f1, basic block {{[0-9a-zA-Z.]+}}, at address`
- `The instruction is     {{[0-9a-f]+}}:       ret`
- `The 1 instructions that write to the affected registers after any authentication are:`
- `1. {{[0-9a-f]+}}: ldp     x29, x30, [sp], #0x10`

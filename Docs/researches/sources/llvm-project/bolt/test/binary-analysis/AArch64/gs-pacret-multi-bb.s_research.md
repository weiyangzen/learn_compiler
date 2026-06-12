# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pacret-multi-bb.s

## Purpose

`sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pacret-multi-bb.s` tests the AArch64 PAC-ret scanner across multi-basic-block dataflow, merge blocks, shrink-wrapped epilogues, and multiple authentication instructions. It is a AArch64 binary-analysis assembly test with 74 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `f_crossbb1`, `f_mergebb1`, `f_shrinkwrapping`, `f_multi_auth_insts`.
- Local labels and CFG anchors: `f_crossbb1`, `f_mergebb1`, `f_shrinkwrapping`, `f_multi_auth_insts`.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--scanners=ptrauth-pac-ret`.

## Control Flow

The lit flow compiles the AArch64 assembly fixture, usually with pointer-authentication architecture flags, then runs `llvm-bolt-binary-analysis` with scanner options such as `--scanners=ptrauth-pac-ret`. The assembly labels define small positive and negative dataflow examples; FileCheck assertions match scanner findings, safe functions, and diagnostic detail. The source contains 2 RUN directive(s) and 10 CHECK assertion(s).

## Dependencies

LLVM lit, FileCheck, clang targeting AArch64 with pointer-authentication architecture flags, and llvm-bolt-binary-analysis. Tools observed in RUN lines: `clang`, `llvm-bolt-binary-analysis`, `FileCheck`.

## Integration Points

Integrates with BOLT binary-analysis scanner coverage. The labels are intentionally named to make scanner output deterministic, and the checks tie assembly dataflow cases to emitted security diagnostics.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures; small instruction scheduling or register-dataflow changes may change scanner findings.

## Test/Build Signals

Primary signals are successful execution of 2 RUN directive(s) and FileCheck matches such as:
- `GS-PAUTH: non-protected ret found in function f_crossbb1, basic block {{[^,]+}}, at address`
- `The instruction is     {{[0-9a-f]+}}:       ret`
- `The 1 instructions that write to the affected registers after any authentication are:`
- `1.     {{[0-9a-f]+}}:      ldp     x29, x30, [sp], #0x10`

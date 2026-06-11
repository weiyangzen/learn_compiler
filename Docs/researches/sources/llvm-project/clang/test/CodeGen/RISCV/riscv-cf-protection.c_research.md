# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-cf-protection.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-cf-protection.c`
- Purpose: validates LLVM module flags produced by `-fcf-protection=branch` and `-mcf-branch-label-scheme=*` on RISC-V, including unused-argument warnings.
- Important symbols/config: many RUN variants across `riscv32/64`, with and without experimental `zicfilp1p0`; checks for module flags `"cf-protection-branch"` and `"cf-branch-label-scheme"`.
- Dependencies: plain `main`; behavior is driven entirely by driver/cc1 flags and emitted module metadata.
- Integration role: ensures frontend flag plumbing reaches IR module flags, and that label-scheme arguments are ignored when branch protection is absent.
- Risks: warning wording and exact module flag encoding are frozen by this test.
- Study notes: default branch label scheme is asserted to be `func-sig`; the extension presence is not required for metadata emission in all RUN lines.

# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmsac-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmsac-out-of-range.c`
Purpose: negative tests for fused multiply-subtract-accumulate intrinsics with invalid RM. Coverage again spans vv/vf and policy suffixes.

Important symbols/configuration: the family is `__riscv_vfmsac_*_f32m1_rm*`, always passed RM `5`, with expected valid range `[0, 4]`. Signatures follow the accumulator-style `vd, vs1/rs1, vs2` pattern.

Dependencies/integration role: this extends the same frontend RM validation to another fused-op mnemonic. In aggregate, these files check that all generated FP ternary intrinsics share identical semantic constraints.

Risks/study notes: because the files are nearly isomorphic, failures often point to per-family table generation mistakes rather than parser issues.

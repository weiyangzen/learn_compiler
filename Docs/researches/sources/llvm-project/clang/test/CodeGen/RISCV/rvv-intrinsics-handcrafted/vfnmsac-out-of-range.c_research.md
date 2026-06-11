# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmsac-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmsac-out-of-range.c`
Purpose: negative tests for fused negative multiply-subtract-accumulate intrinsics with invalid RM. This completes the visible set of negative fused FP mnemonic checks.

Important symbols/configuration: uses `__riscv_vfnmsac_*_f32m1_rm*` with illegal RM `5` and expected range `[0, 4]`, over `vfloat32m1_t` and `vbool32_t`. All standard policy suffixes are present.

Dependencies/integration role: final semantic guard for one FP fused-op family in the RVV intrinsic header surface. Together with the other files, it gives high confidence that RM checking is applied uniformly across generated floating intrinsic entries.

Risks/study notes: maintenance burden is mostly duplication, but that duplication is intentional coverage. If one family’s generated metadata diverges, this file isolates it quickly.

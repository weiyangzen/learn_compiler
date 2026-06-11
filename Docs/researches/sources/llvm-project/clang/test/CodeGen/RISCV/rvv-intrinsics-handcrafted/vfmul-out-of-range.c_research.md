# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmul-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmul-out-of-range.c`
Purpose: negative tests for FP multiply intrinsics with explicit RM. It is the multiplicative counterpart to `vfadd` and `vfdiv`.

Important symbols/configuration: tested calls are `__riscv_vfmul_*_f32m1_rm*`, all with illegal RM `5` and expected range `[0, 4]`. Types remain `vfloat32m1_t`, scalar `float`, and `vbool32_t`.

Dependencies/integration role: confirms RM validation works for standard binary FP ops across every suffix-expanded wrapper. It belongs to the broad header semantic regression set.

Risks/study notes: as with similar files, only one element type/LMUL is used because the check targets shared metadata, not per-type lowering.

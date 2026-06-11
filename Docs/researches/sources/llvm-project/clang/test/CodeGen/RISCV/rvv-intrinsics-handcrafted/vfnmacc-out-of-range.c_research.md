# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmacc-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfnmacc-out-of-range.c`
Purpose: negative tests for fused negative multiply-accumulate intrinsics with invalid RM. It mirrors the structure of the other fused FP files.

Important symbols/configuration: `__riscv_vfnmacc_*_f32m1_rm*` is used with RM `5`, expecting `[0, 4]`, across vv/vf and all visible policy suffixes. The operation family is distinct only in mnemonic and sign behavior.

Dependencies/integration role: this ensures the generated builtin metadata covers negative fused operations, not just positive fused ones. It extends semantic consistency across the full FMA/FNMA set.

Risks/study notes: since arithmetic meaning is not observed, the file’s value is primarily family coverage. Compare with `vfmacc` to spot the common API skeleton.

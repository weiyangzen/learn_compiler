# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfncvtbf16s.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfncvtbf16s.c`
Purpose: overloaded API test for narrowing bf16 conversion via `__riscv_nds_vfncvt_bf16`. Important symbols/config: `+v +xandesvbfhcvt`, `@llvm.riscv.nds.vfncvt.bf16.s.*`, default RM immediate `7`, explicit `__RISCV_FRM_RNE` as `0`, and poison passthrough. Dependencies/integration: ensures overload resolution distinguishes the no-RM and RM-taking forms while keeping the same backend intrinsic family. Risks/study notes: the important distinction is arity-based overload choice, not mask/policy handling, since none are present in this file.

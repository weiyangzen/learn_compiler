# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfpmadb.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfpmadb.c`
Purpose: checks lowering of Andes packed-half floating operation `__riscv_nds_vfpmadb_vf_*` across plain, masked, RM, and RM+masked forms. Important symbols/config: `+xandesvpackfph`, scalar `float op2`, vector `vfloat16* op1`, backend names `@llvm.riscv.nds.vfpmadb` / `.mask`, default RM immediate `7`, explicit `RNE` as `0`, and masked policy immediate `3`. Dependencies/integration: validates scalar-vector builtin signatures from `<andes_vector.h>` and exact IR operand order, including poison passthrough for non-policy calls. Risks/study notes: important to track that masked variants append both mask and policy operands, and that scalar precision stays `f32` while the vector stays `f16`.

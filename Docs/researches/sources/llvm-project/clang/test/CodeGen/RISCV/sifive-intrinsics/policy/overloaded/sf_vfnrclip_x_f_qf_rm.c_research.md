# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_x_f_qf_rm.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_x_f_qf_rm.c`
Purpose: Variant of the previous test that supplies an explicit rounding-mode argument `2` to the overloaded API. Important symbols are identical wrapper families, but the check changes from default `i64 7` to explicit `i64 2`, isolating RM forwarding. Integration role is narrow but important: it distinguishes the overload set with explicit RM from the default-RM overloads. Risk/study note: policy bits are still only checked in IR call operands, so backend instruction selection differences are out of scope.

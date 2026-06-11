# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_xu_f_qf_rm.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_xu_f_qf_rm.c`
Purpose: Explicit-RM version of the unsigned narrowing-clip tests. Important checks pin RM operand `2` for both masked and unmasked overloads while preserving the same policy immediates. Integration role is to ensure the overloaded unsigned API with explicit RM lowers to `llvm.riscv.sf.vfnrclip.xu.f.qf*` rather than the default-RM forms. Risk/study note: like the signed RM file, it is a pure lowering contract test, not an execution test.

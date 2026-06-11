# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vd4dotu.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vd4dotu.c`
Purpose: overloaded coverage for fully unsigned dot-product `__riscv_nds_vd4dotu`. Important symbols/config: maps to `@llvm.riscv.nds.vd4dotu` / `.mask` across `u32` and `u64` destinations and uses policy immediate `3` for non-policy lowering. Dependencies/integration: another overload-dispatch test that confirms vector unsigned families pick the correct intrinsic basename and mangled type tuple. Risks/study notes: compare with the signed and mixed-sign files; the only visible behavioral axis here is signedness-driven name selection.

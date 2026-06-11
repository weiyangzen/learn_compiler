# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vd4dotsu.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vd4dotsu.c`
Purpose: overloaded resolution test for mixed signed/unsigned dot-product `__riscv_nds_vd4dotsu`. Important symbols/config: CHECKs target `@llvm.riscv.nds.vd4dotsu` and `.mask`, with `vs1` signed and `vs2` unsigned, still using default policy immediate `3`. Dependencies/integration: confirms that the overloaded frontend API preserves asymmetric operand signedness when selecting the backend builtin/intrinsic. Risks/study notes: this is the overload case most likely to regress if type-based dispatch collapses signedness distinctions.

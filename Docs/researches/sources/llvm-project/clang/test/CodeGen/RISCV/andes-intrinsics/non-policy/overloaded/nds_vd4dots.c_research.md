# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vd4dots.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vd4dots.c`
Purpose: verifies overloaded API resolution for signed dot-product builtin `__riscv_nds_vd4dots`. Important symbols/config: same `+xandesvdot` setup as non-overloaded tests, but one overloaded symbol must resolve to all typed `@llvm.riscv.nds.vd4dots` / `.mask` variants with default policy immediate `3`. Dependencies/integration: the integration role is overload selection in `<andes_vector.h>` plus downstream LLVM intrinsic emission. Risks/study notes: this file is mainly about frontend overload dispatch; mismatched operand signedness or LMUL should fail by choosing the wrong builtin signature or intrinsic suffix.

# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dotsu.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dotsu.c`
Purpose: CodeGen coverage for non-overloaded Andes mixed-sign dot-product intrinsics `__riscv_nds_vd4dotsu_vv_*` and masked `*_m`. Important symbols/config: `+zve64x +xandesvdot`, RV64 triple, result families `vint32*` from `i8/u8` inputs and `vint64*` from `i16/u16`, with CHECKs for `@llvm.riscv.nds.vd4dotsu` and `.mask` carrying policy immediate `3`. Dependencies/integration: relies on `<andes_vector.h>` type aliases and builtin declarations, and verifies Clang builtin selection plus exact LLVM intrinsic mangling across LMUL/mask shapes. Risks/study notes: the high-value detail is signedness asymmetry on `vs1`/`vs2`, correct boolean mask width pairing, and preserving the `nxvXi32/i64` to `nxvYi8/i16` lane ratio.

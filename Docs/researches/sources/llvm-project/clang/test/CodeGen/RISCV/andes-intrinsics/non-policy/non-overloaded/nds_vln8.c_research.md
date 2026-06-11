# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vln8.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vln8.c`
Purpose: CodeGen coverage for signed Andes special-load builtins `__riscv_nds_vln8_v_*` and masked `*_m`. Important symbols/config: `+xandesvsintload`, pointer `const void *base`, CHECKs for `@llvm.riscv.nds.vln.*` and `.mask`, unmasked poison passthrough, masked policy immediate `3`, and full LMUL spread from `i8mf8` to `i8m8`. Dependencies/integration: validates how Clang lowers pointer-based vector loads from `<andes_vector.h>` builtins into target intrinsics, including mask-width matching. Risks/study notes: the key study point is that the intrinsic name is load-width specific (`vln` here) while the result type drives the mangled vector length.

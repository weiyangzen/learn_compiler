# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfpmadt.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vfpmadt.c`
Purpose: identical coverage pattern to `vfpmadb`, but for the sibling builtin family `__riscv_nds_vfpmadt_vf_*`. Important symbols/config: same `+xandesvpackfph` gate, same LMUL ladder, same RM encoding (`7` default, `0` for `__RISCV_FRM_RNE`), and same `.mask` policy immediate `3`, but CHECKs target `@llvm.riscv.nds.vfpmadt`. Dependencies/integration: this isolates builtin-name-to-intrinsic-name mapping for the `vfpmadt` opcode family. Risks/study notes: because the file is structurally repetitive, accidental copy/paste regressions in intrinsic names or suffixes are exactly what this test is meant to catch.

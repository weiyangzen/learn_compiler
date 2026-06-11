# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vln8.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vln8.c`
Purpose: overloaded coverage for masked signed special loads via `__riscv_nds_vln8(mask, base, vl)`. Important symbols/config: only masked forms are present in the prompt, CHECKs target `@llvm.riscv.nds.vln.mask.*`, and policy immediate `3` is carried through all LMULs. Dependencies/integration: tests overload dispatch from mask type plus pointer base into the signed load intrinsic family. Risks/study notes: this is a partial view of the overloaded API surface; only masked forms are evidenced here, so do not infer unmasked overload coverage from this file alone.

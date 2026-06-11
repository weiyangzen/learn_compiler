# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vd4dotu.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vd4dotu.c`
Purpose: verifies fully unsigned Andes dot-product intrinsics `__riscv_nds_vd4dotu_*` lower to `llvm.riscv.nds.vd4dotu*`. It exercises unsigned 8-bit to `u32` and unsigned 16-bit to `u64` accumulation, again across `_tu/_tum/_tumu/_mu`. Important symbols are unsigned destination types `vuint32*`/`vuint64*`, overloaded APIs, and the same policy immediates in masked forms. Integration role: this completes the signedness matrix for Andes dot instructions and checks that destination unsignedness does not disturb intrinsic selection. Risks/study notes: this file is structurally parallel to the previous two, so inconsistencies across the trio would be a strong signal of table-generation bugs.

# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_ld1_vnum.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_ld1_vnum.c`
- Purpose: extends `ld1` coverage to vnum-based addressing, where the source pointer is advanced by a scalable vector-length multiple.
- Important symbols/config: `svld1_hor_vnum_za*` and `svld1_ver_vnum_za*`; codegen computes `vscale << 4`, multiplies by `vnum`, adjusts the pointer, truncates `vnum` for slice-index arithmetic, then issues the load intrinsic.
- Dependencies/integration: relies on `llvm.vscale.i64()` plus the same SME `ld1*` intrinsics as the non-vnum test.
- Risks/study notes: mixed scalable and fixed-width arithmetic is the key hazard; study how pointer displacement and slice-base adjustment are both derived from `vnum` but represented separately in IR.

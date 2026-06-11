# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfh.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfh.c`
- Purpose: checks halfword prefetch (`svprfh`) lowering for direct, `vnum`, and gather/index forms.
- Important symbols/config: standard harness; immediate policies still map to `i32 0..13`; gather tests remain disabled for SME.
- Dependencies/integration: predicate conversion targets `<vscale x 8 x i1>`; `svprfh_vnum` GEPs in `<vscale x 8 x i16>` units; `*_base_index` forms scale the scalar index by 2.
- Risks/study notes: compare with `prfb/prfw/prfd` to see the consistent pattern: same ACLE surface, same policy enum encoding, only predicate width and scale factor vary with element size.

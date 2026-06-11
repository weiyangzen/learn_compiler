# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_qrshr.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_qrshr.c`
- Purpose: validates saturating rounded shift-right narrow “x2” operations.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3,A4,A5)` composes names for overloaded and non-overloaded forms; tested builtins are `svqrshrn`, `svqrshrun`, all with immediate shift `16`.
- Dependencies: `arm_sve.h`; intrinsics `sqrshrn.x2`, `uqrshrn.x2`, `sqrshrun.x2`; SME/SVE feature combinations in RUN lines.
- Integration role: checks immediate shift arguments are passed through and tuple source aggregates are expanded correctly.
- Risks: only one immediate value and one width pair are covered; no diagnostic coverage for invalid shifts.
- Study notes: compare against `qcvtn.c`: both use x2 aggregate coercion, but this file adds immediate handling and signed/unsigned rounding variants.

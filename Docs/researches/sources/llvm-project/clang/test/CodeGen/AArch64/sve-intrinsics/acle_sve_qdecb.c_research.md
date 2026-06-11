# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecb.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecb.c`
- Purpose: checks saturating decrement-by-byte-count intrinsics `svqdecb*` for scalar integer results with explicit pattern/count arguments.
- Important symbols/config: `SVE_ACLE_FUNC` toggles overloaded naming; pattern enums such as `SV_POW2`, `SV_VL1`, `SV_VL2`, `SV_VL3` are asserted as immediate operands to `sqdecb`/`uqdecb`.
- Dependencies/integration: lowerings use scalar intrinsics `llvm.aarch64.sve.{s,u}qdecb.n32/n64`; the second immediate is the predicate pattern, the third is the multiplier/count.
- Risks/study notes: there are no vector-result forms in this file, so it isolates the scalar-counter semantics of qdec byte operations; regressions usually show as wrong immediate encoding rather than type mismatches.

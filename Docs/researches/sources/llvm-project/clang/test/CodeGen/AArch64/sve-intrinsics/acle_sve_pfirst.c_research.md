# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pfirst.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pfirst.c`
- Purpose: checks lowering of `svpfirst_b`, which computes the first active element in a predicate under another predicate.
- Important symbols/config: uses `SVE_ACLE_FUNC` to cover overloaded and non-overloaded forms; expected intrinsic is `llvm.aarch64.sve.pfirst.nxv16i1`.
- Dependencies/integration: operates purely on `svbool_t`; no width conversion is needed because the ACLE form here is the generic boolean predicate form.
- Risks/study notes: useful as a baseline for predicate-manipulation intrinsics that return predicates rather than scalars; regressions would show up as wrong intrinsic selection, not arithmetic IR differences.

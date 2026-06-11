# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ptest.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ptest.c`
- Purpose: verifies predicate-test intrinsics returning scalars: `svptest_any`, `svptest_first`, and `svptest_last`.
- Important symbols/config: only `MODE_ATTR`; no overloaded-name macro because calls use the canonical ACLE names directly.
- Dependencies/integration: all three forms lower to scalar `i1` results from `llvm.aarch64.sve.ptest.{any,first,last}.nxv16i1`.
- Risks/study notes: useful for separating predicate-to-scalar queries from predicate-to-predicate transforms; regressions here would likely affect control-flow generation in user code relying on predicate conditions.

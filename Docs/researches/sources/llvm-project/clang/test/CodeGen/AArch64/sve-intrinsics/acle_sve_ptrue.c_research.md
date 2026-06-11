# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ptrue.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ptrue.c`
- Purpose: broad coverage for predicate-constructor intrinsics `svptrue_b*` and patterned `svptrue_pat_b*`.
- Important symbols/config: uses `MODE_ATTR` only; checks encode `SV_*` pattern enums as concrete `i32` immediates to `llvm.aarch64.sve.ptrue.*`.
- Dependencies/integration: `b8` returns the intrinsic result directly, while `b16/b32/b64` require `convert.to.svbool.*`; patterned constructors demonstrate mappings for `SV_POW2`, `SV_VL1`..`SV_VL256`, `SV_MUL4`, `SV_MUL3`, and `SV_ALL`.
- Risks/study notes: this file is effectively a table asserting Clang’s enum-to-immediate mapping; if those immediates change, many SVE predicate-creation call sites would silently alter semantics.

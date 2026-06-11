# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cnot.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cnot.c`
- Purpose: verifies `svcnot` lowering for signed/unsigned integer element types across `_z`, `_m`, and `_x` policy variants.
- Important symbols/config: same `MODE_ATTR` and `SVE_ACLE_FUNC` pattern; `_z` tests zeroing inactive lanes, `_m` passes an explicit `inactive` vector, `_x` expects `undef`; 8-bit cases use the full `svbool_t` directly, wider lanes require `convert.from.svbool`.
- Integration, dependencies, risks, study notes: lowers to `llvm.aarch64.sve.cnot.*`; this file is mostly about policy semantics and predicate narrowing, so the sharp edge is preserving exact inactive-lane behavior and choosing the correct predicate shape for 16/32/64-bit element widths.

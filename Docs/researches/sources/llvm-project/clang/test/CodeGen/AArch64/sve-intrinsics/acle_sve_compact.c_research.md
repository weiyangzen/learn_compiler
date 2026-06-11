# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_compact.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_compact.c`
- Purpose: tests `svcompact` lowering for `s32/s64/u32/u64/f32/f64`, i.e. pack active lanes selected by the predicate into the front of the result vector.
- Important symbols/config: only `SVE_ACLE_FUNC` is needed here; overloaded and non-overloaded C/C++ entry points are checked, and all cases use `convert.from.svbool` before `llvm.aarch64.sve.compact.*`.
- Integration, dependencies, risks, study notes: depends on `<arm_sve.h>` and compact intrinsics only; notable scope limit is that this prompt shows only 32/64-bit integer and float coverage, so any conclusions about 8/16-bit support would be outside the visible evidence.

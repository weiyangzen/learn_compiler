# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_unpkhi.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_unpkhi.c`
Purpose: tests `svunpkhi` ACLE builtins, which widen the high half of a vector or predicate. It verifies signed (`sunpkhi`), unsigned (`uunpkhi`), and predicate (`punpkhi`) lowering, including overloaded and non-overloaded ACLE spellings.
Important symbols/config: `SVE_ACLE_FUNC` switches between overloaded and suffixed names; wrappers cover `s16/s32/s64`, `u16/u32/u64`, and `svbool_t`. Integration role is frontend name resolution plus mapping to exact LLVM intrinsics such as `llvm.aarch64.sve.sunpkhi.*` and predicate conversions back to `svbool_t`. Risk: predicate tests depend on the current “narrow intrinsic then convert to `svbool`” lowering sequence, not just semantic equivalence.

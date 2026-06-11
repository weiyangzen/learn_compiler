# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef4.c

Source group: `group-005144-0b6f83c2e203`
Grouped report: `Docs/researches/groups/group-005144-0b6f83c2e203_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef4.c`
Purpose: extends undef coverage to `svundef4_*` ACLE builtins returning `x4` tuples. It asserts exact scalable aggregate return types for integer, FP, `mfloat8`, and `bfloat16`.
Important symbols/config: same `MODE_ATTR` pattern; wrappers like `test_svundef4_f64` and `test_svundef4_bf16`; latest ABI compile checks include SME streaming compatibility. Integration role is maximal tuple-size coverage in this undef family. Risk: exact aggregate IR and ABI spelling are intentionally locked, so backend/frontend representation refactors will break this test.

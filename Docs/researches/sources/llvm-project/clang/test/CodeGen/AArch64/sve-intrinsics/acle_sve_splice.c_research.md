# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_splice.c

Source group: `group-005141-da53a4311948`
Grouped report: `Docs/researches/groups/group-005141-da53a4311948_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_splice.c`
- Purpose: verifies `svsplice_*` lowering for integer, unsigned, floating, and `bfloat16` element types.
- Important symbols/configuration: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` handles overloaded vs explicit names; `-fclang-abi-compat=latest` is required in all runs.
- Codegen pattern under test: 8-bit forms pass `svbool_t` directly to `llvm.aarch64.sve.splice.nxv16i8`, while wider element widths first narrow the predicate via `llvm.aarch64.sve.convert.from.svbool.*` before calling the width-specific splice intrinsic.
- Dependencies/integration: exercises predicate-shape conversion logic shared by many SVE builtins and checks identical behavior in C and C++.
- Risks/study notes: `test_svsplice_bf16` is intentionally special, carrying `expected-warning` for implicit declaration of `svsplice_bf16`; this suggests the test is guarding current header/API exposure behavior as well as codegen expectations.

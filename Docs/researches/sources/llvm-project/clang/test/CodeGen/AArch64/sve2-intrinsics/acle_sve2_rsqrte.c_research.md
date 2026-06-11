# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsqrte.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rsqrte.c`
- Purpose: Minimal CodeGen coverage for unsigned reciprocal square-root estimate `svrsqrte_u32` in predicated `_z/_m/_x` forms.
- Important symbols/config: compiled with `-fclang-abi-compat=latest`; uses the standard `SVE_ACLE_FUNC` overload harness and AArch64 SVE2 target features.
- Lowering details: all forms map to `llvm.aarch64.sve.ursqrte.nxv4i32`; `_z` passes `zeroinitializer` as inactive input, `_m` passes the explicit `inactive` operand, and `_x` passes `undef`, which is the key distinction the checks enforce.
- Dependencies/integration role: validates predication policy encoding for an estimate-style intrinsic where inactive-lane semantics matter in IR operands rather than separate preselect logic.
- Risks/study notes: only `u32` is visible here, so type coverage is intentionally narrow; because `_x` relies on `undef`, this test is sensitive to backend conventions around inactive-lane representation.

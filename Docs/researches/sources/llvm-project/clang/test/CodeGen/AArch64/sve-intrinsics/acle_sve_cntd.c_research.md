# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntd.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntd.c`
- Purpose: same coverage shape as `cntb`, but for doubleword element counts via `svcntd()` and `svcntd_pat(...)`.
- Important symbols/config: bare `svcntd()` is `llvm.vscale.i64()` shifted left by 1; patterned forms map to `llvm.aarch64.sve.cntd(i32 imm)` unless the count is compile-time fixed and folded directly.
- Integration, dependencies, risks, study notes: validates frontend constant folding and correct enum-to-immediate encoding for the `cntd` builtin family; useful ABI-wise because these scalar length queries are part of vector-length-dependent code generation rather than normal vector IR operations.

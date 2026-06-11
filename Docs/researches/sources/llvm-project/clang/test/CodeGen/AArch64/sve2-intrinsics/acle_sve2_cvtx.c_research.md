# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtx.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtx.c`
Purpose: verifies `svcvtx` exact narrowing from `f64` to `f32` under zeroing, merging, and “don’t care” predication styles. Important symbols/configuration: `_z`, `_m`, and `_x` are all present, making inactive-lane policy explicit in the checks. Dependencies/integration: all wrappers lower through `convert.from.svbool` into `llvm.aarch64.sve.fcvtx.f32f64`; `_z` uses a `zeroinitializer`, `_m` passes the inactive vector, `_x` passes `undef`. Risks/study notes: this is a compact reference for how Clang models the three predication flavors in IR, which matters for later optimization legality.

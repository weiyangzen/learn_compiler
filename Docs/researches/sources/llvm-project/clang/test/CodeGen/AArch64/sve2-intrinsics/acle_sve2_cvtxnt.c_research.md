# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtxnt.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cvtxnt.c`
Purpose: tests `svcvtxnt`, the exact narrowing-top variant from `f64` to `f32`. Important symbols/configuration: only `_m` and `_x` forms exist here; `_x` uses an `even` seed vector instead of `undef`. Dependencies/integration: after predicate conversion, wrappers call `llvm.aarch64.sve.fcvtxnt.f32f64`, preserving the inactive/even destination operand. Risks/study notes: the distinction from plain `svcvtx` is easy to miss; this file specifically protects the “top-half insert into existing vector” lowering path.

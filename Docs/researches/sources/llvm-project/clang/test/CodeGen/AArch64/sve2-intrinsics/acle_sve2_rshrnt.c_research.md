# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rshrnt.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rshrnt.c`
- Purpose: Covers the “top” merge narrowing form `svrshrnt`, where a narrow destination vector is updated from rounded, shifted wide inputs.
- Important symbols/config: same macro/run harness; each function takes an existing narrow accumulator `op` plus a widened source `op1`, with immediate endpoints `1` and destination bit width.
- Lowering details: checks `llvm.aarch64.sve.rshrnt.*`; unlike `rshrnb`, the intrinsic takes both the existing narrow vector and the widened vector, matching the semantic “write top half” shape.
- Dependencies/integration role: complements `rshrnb` by validating Clang’s lowering for merge-style narrowing instructions that preserve part of an existing vector.
- Risks/study notes: visible file only tests constant immediates and basic width/signedness combinations; any mistakes in lane placement semantics would only be inferred from intrinsic selection, not executed behavior.

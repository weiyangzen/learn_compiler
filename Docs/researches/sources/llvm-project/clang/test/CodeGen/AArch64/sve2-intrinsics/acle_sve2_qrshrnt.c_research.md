# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrnt.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrnt.c`
Purpose: covers `svqrshrnt_n_*`, the “top” variant of narrowing rounded saturating right shifts where a destination vector is merged with narrowed results from a wider source vector. It checks direct lowering to `llvm.aarch64.sve.{sqrshrnt,uqrshrnt}`.

Important symbols/configuration: same `SVE_ACLE_FUNC` overloaded-form switch and dual C/C++ `RUN` coverage as sibling tests. Each function takes an existing narrow vector `op` plus a wider source `op1`, and checks immediates `1` and width-max values (`8`, `16`, `32`).

Dependencies/integration role: depends on `<arm_sve.h>` and the compiler’s mapping of ACLE top-half merge semantics into the corresponding LLVM intrinsic with the destination vector passed as the first operand. This is specifically guarding the operand ordering and result-type wiring.

Risks/study notes: the main failure mode would be operand order regression, since these APIs differ from the `_b` forms by taking a seed/destination vector. Study the IR signatures: they make the merge role explicit by passing the narrow vector through to the intrinsic rather than synthesizing it in IR.

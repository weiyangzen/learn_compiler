# Research: sources/llvm-project/clang/test/CodeGen/arm-bf16-reinterpret-intrinsics.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-reinterpret-intrinsics.c`
Purpose: exhaustively verifies bf16 reinterpret intrinsics on AArch32 NEON+bf16. The file checks that `vreinterpret{,q}_*_*` wrappers lower to plain `bitcast`s between bf16 vectors and integer/float/poly vector types, with a commented `poly128_t` TODO showing missing AArch32 support. Integration is entirely through `<arm_neon.h>` plus `instcombine`; risk is that this test is intentionally sensitive to canonicalized IR shapes, including cases where the result is returned directly from the incoming SSA value.

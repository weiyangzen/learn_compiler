# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_factor.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_factor.cpp`
- Purpose: IR regression for explicit-factor unroll metadata on a plain loop.
- Important symbols/configuration: `func(start,end,step)` remains structurally unchanged in IR, but the loop metadata must contain `!"llvm.loop.unroll.count", i32 4` plus `!"llvm.loop.unroll.enable"`.
- Integration role: shows OpenMP unroll here is metadata-driven rather than synthetically cloning the loop in Clang IRGen for this case; risk is losing or mis-tagging metadata during lowering. Study note: contrast with `tile` tests, which rewrite loop structure, versus `unroll` here, which only annotates it.

# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-neon-vectors.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-neon-vectors.cpp`
Purpose: checks target-specific Itanium names for NEON vector typedefs on ARM32 vs AArch64, with optional BF16 and MFloat8 features. Functions `f1`-`f14` verify that typedefs like `int32x2_t`, `poly8x16_t`, `float64x2_t`, `bfloat16x4_t`, and `mfloat8x16_t` map to the right ABI builtin vector names. Integration role: protects target lowering from frontend typedef spelling. Risk: feature-gated element types (`bf16`, `mfloat8`) add target-conditional branches that can drift.

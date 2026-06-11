# Research: sources/llvm-project/llvm/benchmarks/PointerUnionBM.cpp

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/llvm/benchmarks/PointerUnionBM.cpp`
- Purpose: benchmarks `PointerUnion` type checks and null checks across fixed-width and variable-width tag encodings with randomized mixes of aligned pointer types.
- Important symbols/configuration: aligned slot templates `A4`, `A8`, `A32`; `TypeList` metaprogramming helpers; random fillers `fillRandom` / `fillRandomWithNulls`; split policies `TwoTierSplit` and `ThreeTierSplit`; union aliases `PtrUnion`, `PtrUnion2T`, `PtrUnion3T`; generic benchmarks `BM_Isa` and `BM_IsNull`; explicit registrations named like `Isa/PU2T/8/Tier1`.
- Dependencies: Google Benchmark, `llvm/ADT/PointerUnion.h`, `llvm/Support/Casting.h`, `<random>`, `<vector>`, `<cstddef>`.
- Integration role: targeted performance characterization of `PointerUnion` representation strategies, especially low-bit tagging tradeoffs as variant count exceeds fixed-width capacity.
- Risks: benchmarks operate on static singleton slot objects and randomized arrays, so they do not capture cache-locality or allocation behavior from real AST/IR object graphs; null mix fixed at 50% is synthetic.
- Study notes: this is the most template-heavy benchmark in the subset. The compile-time type-generation machinery exists purely to instantiate realistic union shapes without hand-writing many aliases.

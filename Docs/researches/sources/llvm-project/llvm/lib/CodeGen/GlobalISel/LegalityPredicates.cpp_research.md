# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalityPredicates.cpp

Source group: `group-006280-3e3c43247911`
Grouped report: `Docs/researches/groups/group-006280-3e3c43247911_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalityPredicates.cpp`
- Purpose: library of small predicate factories used when defining legality rules in `LegalizerInfo`.
- Important symbols/config:
  - Exposes closures such as `typeIs`, `typeInSet`, `isScalar`, `isPointer`, `scalarNarrowerThan`, `sameSize`, `numElementsNotPow2`, `atomicOrderingAtLeastOrStrongerThan`, and memory-descriptor-aware predicates.
  - Contains an MSVC/x86-specific pragma workaround to keep optimizations enabled.
- Dependencies/integration:
  - Operates purely on `LegalityQuery`, `LLT`, and `MMODescrs`; intended for composition in target legality tables.
- Behavior highlights:
  - Covers scalar/vector/pointer classification, size comparisons, element-type checks, tuple/pair membership, memory size/alignment shape, and atomic ordering.
- Risks:
  - Lambdas capture copied vectors/sets; fine for table construction, but behavior depends entirely on caller-supplied type indices and memory-descriptor indices being correct.
  - Fixed-vector-only predicates deliberately exclude scalable vectors in several cases.
- Study notes:
  - This is reference material for legality-rule DSL usage rather than algorithmic code.
  - Pair/tuple and mem-desc predicates are the most specialized helpers.

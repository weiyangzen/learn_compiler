# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/SimpleSValBuilder.cpp

Source group: `group-005005-f0fa97b71396`
Grouped report: `Docs/researches/groups/group-005005-f0fa97b71396_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/SimpleSValBuilder.cpp`
- Purpose: implements the default symbolic evaluation engine for binary ops, pointer arithmetic/comparisons, symbolic simplification, and known/min/max value queries.
- Important symbols/configuration: `createSimpleSValBuilder()` instantiates it. `evalBinOpNN`, `evalBinOpLL`, and `evalBinOpLN` are the core operator evaluators for nonloc/nonloc, loc/loc, and loc/nonloc cases. `MakeSymIntVal()` performs algebraic reductions for symbol-vs-constant ops. Rearrangement helpers (`tryRearrange`, `doRearrangeUnchecked`) are gated by analyzer option `ShouldAggressivelySimplifyBinaryOperation`. `simplifySVal()` runs a fixpoint simplifier over symbolic trees using constraint-manager facts.
- Dependencies/integration: built directly on `SValBuilder`, `ProgramState`, `ConstraintManager`, `BasicValueFactory`, `MemRegionManager`, and symbolic expression classes like `SymIntExpr`, `SymSymExpr`, `SymbolCast`, and `UnarySymExpr`.
- Risks: many cases still fall back to `UnknownVal`, especially mixed loc/nonloc symbolic forms, pointer-as-integer arithmetic, and unsupported pointer comparisons. Simplification is constraint-sensitive and iterative, which improves precision but can be expensive. There are explicit assertions around equal location bitwidths and several comments noting incomplete pointer modeling.
- Study notes: start with `evalBinOpNN` because it contains most algebraic normalization and constant folding. Then read `evalBinOpLL`/`evalBinOpLN` for memory-address semantics. The inner `Simplifier` in `simplifySValOnce()` is the main bridge from accumulated constraints back into simpler symbolic expressions.

# Research: sources/llvm-project/clang/include/clang/Sema/ScopeInfo.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/ScopeInfo.h`
Purpose: semantic per-function/per-capturing-context state for bodies being parsed, including branches, returns, coroutine state, captures, weak-object diagnostics, and lambda/block/captured-region metadata.

- Important symbols: `sema::FunctionScopeInfo`, `CompoundScopeInfo`, `PossiblyUnreachableDiag`, `Capture`, `CapturingScopeInfo`, `BlockScopeInfo`, `CapturedRegionScopeInfo`, and `LambdaScopeInfo`.
- Configuration/encoding details: `FunctionScopeInfo` uses a compact bitfield-heavy layout for branch/coroutine/ObjC/OpenMP state; capture handling distinguishes by-copy, by-ref, block, VLA, and `this`; lambda state tracks explicit captures, generic-lambda template params, potential captures, and non-ODR-use bookkeeping.
- Dependencies: AST expr/type nodes, captured-stmt support, cleanup info, diagnostics, `DeclSpec`, many LLVM containers, and ObjC/C++/coroutine-specific declarations.
- Integration role: this is the main mutable semantic context while parsing bodies. It accumulates returns for NRVO/type deduction, switch stacks, blocks/byref vars, delayed diagnostics, weak-object uses, coroutine suspend data, and capture lists for blocks/lambdas/OpenMP-style captured regions.
- Risks: very stateful and language-feature-dense; many booleans and side tables must stay synchronized with parser/Sema actions. Weak-object profiling uses custom identity heuristics, so precision is intentionally approximate. Capture bookkeeping for generic lambdas and potentially-evaluated-if-used contexts is subtle and ABI-sensitive.
- Study notes: start with `FunctionScopeInfo` flags and collections, then `Capture`/`CapturingScopeInfo`, then `LambdaScopeInfo` methods like `addPotentialCapture`, `markVariableExprAsNonODRUsed`, and `visitPotentialCaptures`. This header explains most of Sema’s body-local bookkeeping strategy.

# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExprEngineC.cpp

Source group: `group-005002-e1ed36d027e6`
Grouped report: `Docs/researches/groups/group-005002-e1ed36d027e6_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ExprEngineC.cpp`

- Purpose: implements C-style and low-level expression transfer functions used by the main `ExprEngine` dispatcher, including binary/unary operators, casts, declarations, block literals, logical/guarded expressions, and compound literals.
- Important symbols: `VisitBinaryOperator()`, `VisitCast()`, `VisitDeclStmt()`, `VisitUnaryOperator()`, `VisitIncrementDecrementOperator()`, `VisitLogicalExpr()`, `VisitGuardedExpr()`, `VisitBlockExpr()`, and helper `handleLValueBitCast()`. `conjureOffsetSymbolOnLocation()` is a notable precision helper for pointer arithmetic.
- Binary operator behavior: assignment routes through `evalStore()`, compound assignment performs explicit load/cast/binop/store sequencing, and unknown RHS/results often become conjured symbols. Non-assignment additive ops may conjure unknown integral offsets so pointer arithmetic still yields `ElementRegion`-style locations.
- Cast handling: the file enumerates many `CastKind`s. It special-cases lvalue-to-rvalue, bit-cast-style loads, pointer/member-pointer boolean casts, derived/base conversions, dynamic casts, null casts, and falls back to conjured symbols for many unmodeled C++/vector/matrix/member-pointer cases.
- Declaration/block integration: `VisitDeclStmt()` handles explicit initializers, object-under-construction fast paths, and VLA-relevant typedef callbacks; `VisitBlockExpr()` creates a block pointer value and explicitly binds captured regions/copy expressions into the `BlockDataRegion`.
- CFG-sensitive semantics: `VisitLogicalExpr()` reconstructs `&&` / `||` results from predecessor `BlockEdge` history rather than re-splitting state; `VisitGuardedExpr()` picks the chosen branch value by walking predecessor blocks. Both depend on current CFG lowering strategy and can degrade when merges obscure history.
- Unary/value computation: `VisitUnaryOperator()` handles `&`, `*`, unary `+`, `!`, `~`, `-`, and increment/decrement; `VisitUnaryExprOrTypeTraitExpr()` constant-folds `sizeof`/`countof`/related traits when possible; `VisitOffsetOfExpr()` constant-folds `__builtin_offsetof`.
- Dependencies: strongly coupled to `SValBuilder`, `StoreManager`, `CheckerManager`, `ProgramState`, and engine helpers like `evalLoad`, `evalStore`, `escapeValues`, `createTemporaryRegionIfNeeded`, and `getCFGElementRef`.
- Risks: many unsupported cases degrade to `UnknownVal` or conjured symbols; VLA/type-trait support is partial; block-capture binding assumes capture ordering invariants; logical-expression evaluation depends on traversable predecessor history and may lose precision after merges.
- Study notes: this file is the concrete “expression semantics” half of the engine for C-family operations. When tracing a store/load bug, start with `VisitBinaryOperator()`, then follow `evalStore()` / `evalBind()` in `ExprEngine.cpp`.

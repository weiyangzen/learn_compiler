# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/RangedConstraintManager.cpp

Source group: `group-005004-cb25201ec13b`
Grouped report: `Docs/researches/groups/group-005004-cb25201ec13b_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/RangedConstraintManager.cpp`
Purpose: shared front-end logic for range-based constraint solvers. It rewrites symbolic assumptions into normalized comparisons/range queries, strips simple additive adjustments, and delegates the actual narrowing to subclass hooks such as `assumeSymEQ`, `assumeSymLT`, and inclusive-range variants.

Important symbols/configuration:
- `RangedConstraintManager::assumeSym`: top-level dispatcher for boolean assumptions on symbols/symbolic expressions.
  - `SymbolData` falls back to opaque handling.
  - `SymIntExpr` comparison ops become `assumeSymRel(lhs, op, rhs)`.
  - Non-comparison `SymIntExpr` becomes compare-to-zero.
  - `SymSymExpr` pointer comparisons are rewritten into subtraction against zero.
  - Equality ops on non-pointers are canonicalized to a `BO_EQ` symbolic expression, then expressed as equality/disequality to zero.
- `assumeSymInclusiveRange`: normalizes range checks, computes wraparound/adjustment, converts bounds to a common comparison type, then delegates to subclass range hooks.
- `assumeSymUnsupported`: conservative fallback for integral symbols by translating truthiness to `!= 0` or `== 0`.
- `assumeSymRel`: common path for comparison ops; handles `(cmp-expr) ==/!= 0` simplification, wraparound type selection, additive adjustment extraction, type conversion, and dispatch to subclass methods.
- `computeAdjustment`: rewrites `sym +/- const` into base symbol plus modular adjustment.
- Utility helpers `simplifyToSVal` and `simplify` call `SValBuilder::simplifySVal` before solving.

Dependencies:
- Depends on `ProgramState`, `RangedConstraintManager` interface, `BasicValueFactory`, `APSIntType`, `SymbolManager`, symbolic expression classes, and `SValBuilder`.
- Assumes subclass implementations in files like `RangeConstraintManager.cpp` provide the actual range-set semantics.

Integration role:
- This file is the normalization layer between generic analyzer assumptions and the concrete range solver.
- It centralizes expression rewriting so subclasses only solve primitive symbolic relations against constants or inclusive ranges.
- Pointer equality/relational handling is intentionally transformed into pointer-difference constraints, aligning pointer reasoning with integer range machinery.

Risks:
- Correctness depends on subtle normalization choices: pointer comparison reversal, canonical equality construction, and signed/unsigned adjustment coercion.
- Only very limited symbolic shapes are normalized; anything else drops to opaque `!= 0` / `== 0`, which preserves soundness but loses precision.
- `computeAdjustment` only handles a single top-level `+`/`-` constant form.
- Comments note missing support for some comparisons such as `<=>` and richer `Loc <> NonLoc` reasoning.

Study notes:
- Treat this as the adapter layer above the concrete solver.
- The key mental model is: simplify symbol -> peel additive constant -> choose comparison type -> dispatch to primitive range operation.
- The canonicalization of equality to a `BO_EQ` symbol plus comparison to zero is important because downstream code can reason about one symbolic form instead of many.

# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/RangeConstraintManager.cpp

Source group: `group-005004-cb25201ec13b`
Grouped report: `Docs/researches/groups/group-005004-cb25201ec13b_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/RangeConstraintManager.cpp`
Purpose: concrete `RangedConstraintManager` implementation for Clang Static Analyzer that represents symbolic integer constraints as persistent `RangeSet`s, then augments them with symbolic equality/disequality tracking via `EquivalenceClass`. It both narrows states on branch assumptions and infers extra facts from symbolic expressions.

Important symbols/configuration:
- `OperatorRelationsTable`: hard-coded tri-state comparison implication table for `<, >, <=, >=, ==, !=`; used to infer branch truth from prior comparison facts.
- `RangeSet` and `RangeSet::Factory`: persistent normalized range-set algebra (`add`, `unite`, `intersect`, `negate`, `castTo`, `deletePoint`). Handles wraparound/inverted ranges and integer type pinning with `APSIntType`.
- ProgramState traits:
  - `ClassMap`: `SymbolRef -> EquivalenceClass`
  - `ClassMembers`: `EquivalenceClass -> SymbolSet`
  - `ConstraintRange`: `EquivalenceClass -> RangeSet`
  - `DisequalityMap`: `EquivalenceClass -> ClassSet`
- `EquivalenceClass`: union-find-like immutable abstraction for equal symbols, with merge, disequality propagation, dead-member cleanup, and simplification/fixpoint re-assumption.
- `SymbolicRangeInferrer`: derives approximate ranges from symbol structure and stored constraints, with special handling for negation, commuted ops, comparisons, equalities, `!=`, `|`, `&`, `%`.
- `ConstraintAssignor`: writes new constraints back into state and propagates implied equalities/disequalities or extra assumptions such as `a % b != 0 => a != 0`.
- `RangeConstraintManager`: public solver surface implementing `assumeSym*`, `checkNull`, value queries, dead-binding cleanup, and JSON/debug printing.

Dependencies:
- Heavy use of `ProgramState` persistent maps/sets, `APSIntType`/`BasicValueFactory`, symbolic expression hierarchy (`SymExpr`, `SymIntExpr`, `SymSymExpr`, `UnarySymExpr`), and `SValBuilder`.
- Depends on LLVM persistent containers and folding sets for canonicalized `RangeSet` storage.

Integration role:
- This is the main range solver for path-sensitive symbolic execution in Clang SA.
- `getRange()` calls `SymbolicRangeInferrer`, so raw stored constraints are only part of the effective domain; inferred facts from expression structure, equality classes, and comparison history are folded in at query time.
- `setRange()` routes through `ConstraintAssignor`, so updates may rewrite multiple classes/symbols, not just the target one.
- `removeDeadBindings()` maintains solver-state hygiene as symbols die across paths.

Risks:
- Precision/performance tension is explicit: recursive inference over nested expressions has TODOs for laziness/caching and may become expensive.
- `EquivalenceClass::simplify()` can recurse via `reAssume()` to a fixpoint; comments acknowledge potentially quadratic behavior in class count.
- Comparison implication logic depends on `BinaryOperatorKind` ordering (`static_assert`) and hand-maintained truth tables.
- Type-handling is subtle: truncation, sign-conversion, wraparound, `MIN` negation, and cross-signed `!=` reasoning are all correctness-sensitive areas.
- Equality merging currently refuses cross-canonical-type classes; comments note missing symbolic-cast modeling.
- Some range reasoning is intentionally coarse (`fillGaps`, default `infer(T)` fallback), so consumers must expect over-approximation.

Study notes:
- Read in this order: `RangeSet::Factory` algebra -> `EquivalenceClass` state model -> `SymbolicRangeInferrer` -> `ConstraintAssignor` -> `RangeConstraintManager::assumeSym*`.
- Key invariant: stored constraints are attached to equivalence classes, not individual symbols.
- Watch how “truthiness” is encoded: false is concrete zero, true is “non-zero range”, and boolean-like symbolic comparisons get normalized through range constraints.
- The file mixes three layers: low-level interval algebra, relational symbolic facts, and state-lifecycle management; understanding their boundaries is critical.

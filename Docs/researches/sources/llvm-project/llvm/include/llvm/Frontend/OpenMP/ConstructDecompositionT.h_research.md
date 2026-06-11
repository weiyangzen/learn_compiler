# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/ConstructDecompositionT.h

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/ConstructDecompositionT.h`
- Purpose: template utility that decomposes a compound/composite OpenMP directive plus its clauses into leaf directives, materializing spec-implied clauses and returning per-leaf clause lists.
- Important symbols:
  - `ConstructDecompositionT<ClauseType, HelperType>` is the main engine; constructor populates `output` and `errors`.
  - `ErrorCode` captures decomposition failures: no eligible leaf, no privatizing leaf for `allocate`, invalid `if` directive-name modifier, reduction modifier not applied.
  - `leafs` stores internal `(Directive, clause-list)` state; `implicit` owns synthesized clauses with stable addresses.
  - `syms` maps object IDs to original clauses mentioning them; `mapBases` tracks base objects seen in `map` clauses.
  - `HelperType` contract is critical: `getBaseObject` and `getLoopIterVar` drive map/reduction/linear behavior.
- Dependencies:
  - LLVM OpenMP metadata/helpers from `OMP.h`, especially `getLeafConstructsOrSelf`, `isAllowedClauseForDirective`, `isPrivatizingClause`.
  - Clause model from `ClauseT.h`; extensive use of TOMP clause/object wrapper types and trait-based visitation.
  - STL/LLVM containers are chosen for pointer stability and small-buffer efficiency.
- Integration role:
  - Central policy layer between parsed clause AST-like objects and later consumers that need leaf-level semantics.
  - Encodes OpenMP 5.2 decomposition rules inline in clause-specific `applyClause` overloads.
  - Supports both original and synthesized clauses, so downstream code can treat decomposition output as semantically expanded input.
- Risks:
  - Behavior is heavily spec-coupled and version-sensitive; missing updates for new directives/clauses can silently misapply clauses.
  - `syms` keys only on `IdTy`; aliasing/base-object subtleties depend entirely on `HelperType`.
  - `linear` mutates `inputClauses` during processing, so ordering assumptions matter.
  - Some comments mark uncertainty (`// XXX is this ok?`) around target reduction map-base handling.
- Study notes:
  - Read `split()` first: leaf discovery, symbol indexing, early `linear`, general clause pass, late `allocate`.
  - The default clause rule is “apply to unique allowing leaf”; clause overloads override this with spec-specific routing.
  - `firstprivate`, `lastprivate`, `linear`, and `reduction` are the most semantically rich paths and worth tracing end-to-end.

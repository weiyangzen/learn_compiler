# Research: sources/llvm-project/flang/lib/Semantics/check-omp-structure.h

## Purpose

This header declares Flang's `OmpStructureChecker`, the semantic visitor responsible for OpenMP directive and clause structure validation. It defines the OpenMP clause-set aliases, Fortran-specific directive/clause helper sets, public parse-tree visitor hooks, private helper APIs, and mutable state used while checking nested OpenMP constructs. The main implementation is split across `check-omp-structure.cpp` plus sibling implementation files for atomic, loop, and metadirective checks.

## Important APIs/Data Structures

- `OmpClauseSet` is an enum set over `llvm::omp::Clause`, generated with the LLVM OpenMP clause enum size.
- Generated OpenMP clause/directive maps are included from `llvm/Frontend/OpenMP/OMP.inc`.
- The `llvm::omp` namespace defines small Fortran-specific clause/directive sets:
  - `privateSet` for `PRIVATE`, `FIRSTPRIVATE`, and `LASTPRIVATE`.
  - `privateReductionSet` for `REDUCTION` plus private-set clauses.
  - `noWaitClauseNotAllowedSet` for directives whose begin directive cannot accept `NOWAIT` even though end directives may.
- `SymbolSourceMap` maps semantic symbols to source locations, generally for list-item diagnostics.
- `DirectivesClauseTriple` maps a current directive to an enclosing directive and clause set, used for private/reduction conflicts in outer contexts.
- `OmpStructureCheckerBase` specializes `DirectiveStructureChecker` for OpenMP directives, clauses, parser clause nodes, and OpenMP clause enum size.
- `OmpStructureChecker` exposes many `Enter`/`Leave` overloads for program units, scoping constructs, OpenMP constructs, directive specifications, clauses, loops, statements, labels, and generated OpenMP clause alternatives.
- `LoopOrConstruct` is a variant storing either `parser::DoConstruct*` or `parser::OpenMPConstruct*`, used to reason about DO loop nests and OpenMP structured blocks.
- `PartKind` distinguishes specification and execution parts, primarily for declarative vs executable ALLOCATE checks.

## Control Flow

The class is structured as a parse-tree visitor. Public `Enter` and `Leave` functions are invoked by traversal when the semantic pass reaches relevant Fortran and OpenMP nodes. The visitor maintains stacks for scoping units, directive specifications, OpenMP/DO constructs, and source-program parts. These stacks let later clause visitors query the current directive, enclosing directives, enclosing scope, loop nest, and source location.

The private helper methods are grouped by implementation file. Atomic-specific methods validate atomic read/write/update/capture forms. Loop-specific methods validate OpenMP loop nesting, associated loops, iteration variables, collapse/ordered values, rectangular nests, SIMD nesting, and `DIST_LINEAR`. Metadirective-specific methods validate trait selectors, trait properties, scores, and trait-set-specific restrictions. The methods implemented in `check-omp-structure.cpp` cover general directive/clause checking, object analysis, labels/branching, nesting, mapping, dependence, reduction, allocation, cancellation, workshare/workdistribute, and requires rules.

The inline template `Enter(const parser::Statement<A>&)` records the current statement source and updates label maps. When a labeled statement is seen, it stores the target label and compares it to any earlier branch sources so the implementation can reject branches into or out of OpenMP structured blocks. The `FindDuplicate` template provides a generic duplicate-detection helper over iterator ranges, used for modifier and iteration-vector checks.

## Dependencies

The header depends on:

- `check-directive-structure.h` for the generic directive-structure checker base and context APIs.
- Flang parser parse-tree definitions for all visitor node types.
- Flang semantics context, symbol, and OpenMP directive-set declarations.
- `flang/Common/enum-set.h` for clause sets.
- LLVM OpenMP frontend generated metadata from `OMP.inc`.

It forward declares `AnalyzedCondStmt` and `omp::LoopSequence` because related atomic and loop checks are declared here but implemented elsewhere.

## Integration Points

- Semantic traversal instantiates and drives this visitor through `Enter`/`Leave` overloads.
- `OmpStructureChecker` shares its class definition across multiple `.cpp` files, allowing OpenMP checking to be split by feature area while preserving a common state model.
- The generated `GEN_FLANG_CLAUSE_CHECK_ENTER` block must stay in sync with parser clause alternatives and implementation methods.
- The checker integrates with OpenMP directive-set definitions, semantic scopes/symbols, and parser source locations to produce precise diagnostics.

## Risks

- Because this header centralizes state for multiple implementation files, adding a new member or changing stack semantics can affect atomic, loop, metadirective, and general OpenMP checks.
- The class has many visitor overloads and helper methods; signature drift against parser node types or generated OpenMP clauses will break traversal or compilation.
- Inline label tracking in `Enter(const parser::Statement<A>&)` assumes `GetCurrentConstruct()` and source/target label maps remain correctly reset at program-unit boundaries.
- `directiveNest_` uses integer indexes from an enum. Adding a nest category requires updating `LastType` and all related enter/exit logic consistently.
- The header declares helpers for checks implemented in other files, so reviewers must consider cross-file invariants even when editing only one implementation unit.

## Test/Build Signals

- Build signal: any parser or OpenMP enum change should compile through this header, especially generated clause visitor declarations and all `Enter`/`Leave` signatures.
- Unit/regression signal: semantic OpenMP tests should cover constructs declared here across the split implementation files, including label branching, nested directive stacks, loop-specific checks, atomic-specific checks, and metadirective context selectors.
- Header-specific regression risk is best caught by building all Flang semantics OpenMP checker files together, since many private declarations are defined outside this header's main `.cpp`.

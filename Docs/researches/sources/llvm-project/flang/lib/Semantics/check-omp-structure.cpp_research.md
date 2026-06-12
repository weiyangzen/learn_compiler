# Research: sources/llvm-project/flang/lib/Semantics/check-omp-structure.cpp

## Purpose

This file implements most of Flang's semantic structure checks for OpenMP constructs and clauses. It is the main `OmpStructureChecker` visitor implementation for directive spelling/version checks, directive nesting restrictions, clause legality, object-list validation, structured-block constraints, OpenMP `REQUIRES` ordering, and diagnostics for many directive-specific restrictions. The class declaration is in `check-omp-structure.h`; this implementation file also uses helper visitors for WORKSHARE, WORKDISTRIBUTE, UNTIED TASK, directive spelling, and TASKGRAPH bodies.

Several method families declared on `OmpStructureChecker` are intentionally implemented elsewhere, notably loop, atomic, and metadirective-specific checks. This file still coordinates with those families by declaring/using shared class state such as directive nesting counters, context stacks, and object-analysis helpers.

## Important APIs/Data Structures

- `OmpStructureChecker::OmpStructureChecker(SemanticsContext&)` initializes the directive/clause map from generated OpenMP tables and seeds `scopeStack_` with the global scope.
- `Enter`/`Leave` overloads implement parse-tree visitor hooks for OpenMP constructs, declarative constructs, standalone constructs, block constructs, sections, critical, cancel/cancellation point, depobj, dispatch, allocate/allocators, interop, declare target/simd/variant/mapper/reduction, threadprivate/groupprivate, requires, invalid/misplaced directives, many `parser::OmpClause::*` alternatives, program units, scoping constructs, and labeled branch statements.
- `PushContextAndClauseSets`, `PushContext`, `ResetPartialContext`, `FindClause`, `FindClauses`, `GetContext`, `GetContextParent`, `CurrentDirectiveIsNested`, `SetContextClause`, `SetContextClauseInfo`, `CheckAllowed`, `CheckNotAllowedIfClause`, and related APIs come from the `DirectiveStructureChecker` base.
- `dirContext_` from the base class records the active OpenMP directive stack and clause information. This file supplements it with `constructStack_`, `scopeStack_`, `dirStack_`, `partStack_`, `directiveNest_`, `sourceLabels_`, `targetLabels_`, `deviceConstructFound_`, `allocateDirectiveLevel_`, and `visitedAtomicSource_`.
- `SymbolSourceMap` and `DirectivesClauseTriple` drive object-list and outer-context checks for repeated variables, definability, private/reduction conflicts, and clause interactions.
- Local helper visitors:
  - `OmpWorkshareBlockChecker` rejects defined assignment and non-elemental or impure user functions in WORKSHARE bodies.
  - `OmpWorkdistributeBlockChecker` performs analogous checks for WORKDISTRIBUTE.
  - `OmpUnitedTaskDesignatorChecker` rejects THREADPRIVATE variables inside UNTIED TASK regions.
  - `DirectiveSpellingVisitor` walks directive spellings and warns when the source spelling belongs to a later OpenMP version.
  - `TaskgraphVisitor` checks top-level TASKGRAPH body constructs, replayability restrictions, NOGROUP requirements, and disallowed transparent/detachable/undeferred replayable tasks.
- Generated OpenMP tables and sets from `llvm/Frontend/OpenMP/OMP.inc` and `openmp-directive-sets.h` provide directive/clause legality, directive group membership, nesting sets, and version-dependent names.

## Control Flow

The visitor tracks program-unit and block scopes as it enters/leaves Fortran scoping constructs. It also resets branch-label tracking at program-unit boundaries and records labels from `parser::Statement<A>` plus branch targets from GOTO-like statements. `CheckLabelContext` compares the current OpenMP construct against the labeled target's OpenMP construct to reject branches into or out of structured OpenMP blocks.

For an `OpenMPConstruct`, the checker pushes the construct onto `constructStack_`, checks directive spelling, pushes the directive specification onto `dirStack_`, warns about deprecated directives such as `MASTER`, and invokes nested SIMD/target checks when the corresponding nesting counters are active. Individual construct forms then push a directive context with allowed clause sets, validate block structure, run nesting checks, scan enclosed statements, and pop the context on leave.

Clause processing has two layers. `Enter(const parser::OmpClause&)` records the current clause and performs generic object-list analysis for clauses that do not own all checks themselves. Specific `Enter(parser::OmpClause::X)` overloads then validate allowed clauses, modifiers, parameter values, object restrictions, type rules, version gates, and cross-clause interactions. `Leave(const parser::OmpClauseList&)` performs checks that require seeing the full clause list, such as ordered/schedule interactions, simdlen/safelen ordering, duplicate list items in repeated clauses, task detach conflicts, THREADPRIVATE variables in disallowed clauses, duplicate DYN_GROUPPRIVATE access groups, and required-clause checks.

Directive-specific flows include:

- Block constructs enforce required END directives for loosely structured blocks, target/teams nesting constraints, worksharing nesting, WORKSHARE/WORKDISTRIBUTE body restrictions, SINGLE copyprivate/nowait conflicts, target-only-teams shape, and UNTIED TASK threadprivate restrictions.
- Sections constructs require END SECTIONS, match begin/end names, add end clauses to the active context, and check section blocks for invalid branching.
- DECLARE TARGET supports both extended-list and clause forms, validates procedure/object eligibility, rejects generic/procedure-pointer/entry/statement-function arguments, handles deprecated `TO`, checks `ENTER`/`LINK`/`INDIRECT` combinations, and updates `deviceConstructFound_`.
- REQUIRES checks target-related clauses against earlier device constructs and checks `atomic_default_mem_order` against prior atomics without memory-order clauses.
- ALLOCATE and ALLOCATORS split declarative vs executable contexts, validate associated ALLOCATE statements, compare directive list items against allocate-statement objects, enforce allocator requirements in target regions, and handle OpenMP 5.2 deprecation of executable ALLOCATE.
- DEPOBJ, INTEROP, DISPATCH, CRITICAL, CANCEL, CANCELLATION POINT, ORDERED, SCAN, BARRIER, TARGET UPDATE, and TASKGRAPH each have focused validation paths.
- Object helper checks analyze parser OpenMP objects with `evaluate::ExpressionAnalyzer`, collect symbols, reject non-variables, common blocks in inappropriate clauses, procedure pointers, assumed-size arrays, type parameter inquiries, non-definable objects, non-contiguous sections, structure components, Cray pointees, INTENT(IN) pointers, and invalid array sections/substrings depending on the clause.

## Dependencies

This implementation depends heavily on Flang parser and semantics APIs: parse-tree node definitions, parse-tree walking, OpenMP parser utilities, semantic symbol/scope/details types, expression analysis/folding, definability checks, OpenMP modifier helpers, OpenMP utility functions, and diagnostic support through `SemanticsContext`. It also uses LLVM ADT utilities, OpenMP frontend enums/tables, generated OpenMP clause/directive metadata, and language options for the selected OpenMP version.

The file includes sibling semantic helpers (`check-directive-structure.h`, `definable.h`, `resolve-names-utils.h`) and depends on class declarations, type aliases, generated clause visitor declarations, and member state from `check-omp-structure.h`.

## Integration Points

- The class is a semantic checker visitor, so it integrates with the compiler's parse-tree traversal through `Enter`/`Leave` overloads.
- Diagnostics are emitted through `SemanticsContext::Say`, `Warn`, `SayWithDecl`, and message attachments; callers observe errors and warnings through the normal semantic diagnostic pipeline.
- OpenMP legality is driven by generated LLVM OpenMP metadata and the configured OpenMP version, making this file sensitive to updates in `OMP.inc` and directive-set definitions.
- It cooperates with other `OmpStructureChecker` implementation files: this file calls methods such as `CheckSIMDNest`, `CheckAtomic*`, and metadirective trait checks declared in the header but implemented outside this listed file.
- It uses resolved symbols and evaluated expressions, so correct operation assumes earlier name resolution and expression analysis have populated parser names with symbols and evaluation data where possible.

## Risks

- The file is very broad and stateful; incorrect push/pop behavior for `dirContext_`, `dirStack_`, `constructStack_`, `scopeStack_`, `partStack_`, or `directiveNest_` can create cascading false diagnostics or missed diagnostics in nested constructs.
- OpenMP version behavior is scattered through many checks. Updating the standard or generated tables can require manual changes in this file to avoid stale warnings, deprecations, or legality rules.
- Some checks intentionally suppress diagnostics during metadirective context-selector traversal. Regressions in `ContextSelectorNest` handling can produce misleading invalid-clause errors.
- Object-list validation mixes parser forms, semantic symbols, and expression analysis. Null symbols, invalid parser objects, character substrings, common-block expansion, and structure components require careful early exits to avoid poor diagnostics or assertions.
- Duplicate `dirStack_.push_back` in `Enter(const parser::OpenMPConstruct&)` is suspicious from inspection: the file pushes once before deprecation checking and again immediately after for non-`SECTION` directives, while `Leave` pops only once. If intentional, it is not documented here; if not, it can desynchronize `dirStack_`.
- The checker uses many OpenMP set names for nesting restrictions. A directive missing from a set can silently weaken semantic enforcement.

## Test/Build Signals

- Build signal: this file must compile with generated OpenMP headers and all parser/semantics declarations in sync. Macro-generated `CHECK_SIMPLE_CLAUSE` and `GEN_FLANG_CLAUSE_CHECK_ENTER` coverage catches many signature mismatches at compile time.
- Semantic test signals should include Flang tests for invalid clauses, duplicate clauses/list items, OpenMP-version warnings, invalid nesting, required END directives, branch into/out of OpenMP blocks, WORKSHARE and WORKDISTRIBUTE body restrictions, ALLOCATE/ALLOCATORS association rules, DECLARE TARGET forms, REQUIRES ordering, cancellation nesting, ORDERED/DOACROSS rules, map/depend/reduction object restrictions, and malformed invalid/misplaced directives.
- Regression tests should exercise nested contexts and leave paths because most serious failures would appear as diagnostics attributed to the wrong directive or as missed errors after a previous construct changed checker state.

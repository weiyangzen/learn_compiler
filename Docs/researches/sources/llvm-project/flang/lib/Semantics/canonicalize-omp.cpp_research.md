# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-omp.cpp

## Purpose
`canonicalize-omp.cpp` rewrites OpenMP parse-tree constructs at specification/execution boundaries and normalizes OpenMP map modifiers for older OpenMP versions. Its main job is to make parser output reflect semantic placement of utility and allocate directives.

## Important APIs/data structures
The public API is `bool CanonicalizeOmp(SemanticsContext &context, parser::Program &program)`. The internal visitor `CanonicalizationOfOmp` owns `SemanticsContext &context_`, `parser::Messages &messages_`, and `std::map<parser::SpecificationPart *, parser::Block *> blockForSpec_`.

Key methods include `CanonicalizeAllocateDirectives`, `EmbedInExec`, `MakeExecutableAllocateFromDecls`, `MakeExecutableAllocateFromOmps`, `CanonicalizeUtilityConstructs`, `MoveUtilityConstructsFromDecls`, `MoveUtilityConstructsFromOmps`, and `CanonicalizeMapModifiers`.

## Control flow
The visitor pre-visits program-unit and block constructs that contain both a specification part and an execution block, recording a mapping from spec part to execution block. On leaving each specification part, it moves trailing OpenMP utility directives from declaration/declarative lists to the front of the execution block.

If the execution block starts with an `ALLOCATE` statement, trailing OpenMP declarative allocate directives at the end of the specification part are converted into nested executable OpenMP allocate constructs around that statement. Separately, when visiting `OmpMapClause`, the pass rewrites OpenMP 6.0-style modifiers into pre-6.0 forms when `OpenMPVersion < 60`.

## Dependencies
The file depends on `canonicalize-omp.h`, parser walking and parse-tree definitions, OpenMP directive sets, and `SemanticsContext` language options and messages. It uses parser list/variant layouts for specification constructs, declaration constructs, OpenMP declarative constructs, and executable constructs.

## Integration points
This pass runs before OpenMP semantic validation so boundary directives are checked as executable constructs where appropriate. It also prepares map clauses for the OpenMP modifier validation framework by matching the active language version.

## Risks
The pass relies on precise tuple/list alternatives in `SpecificationPart`; parser layout changes can break extraction. It only moves trailing utility/allocate constructs, so directives not at the boundary remain declarative. The allocate rewrite nests directives in reverse order around the first execution statement, so order preservation is important. Version-based map modifier rewriting must track OpenMP specification changes.

## Test/build signals
Tests should cover utility directives at the end of specification parts, `error at(execution)`, adjacent OpenMP allocate directives before an `ALLOCATE` statement, both declaration-list and OpenMP-declarative-list storage cases, and map modifier output under OpenMP versions below and at/above 6.0.

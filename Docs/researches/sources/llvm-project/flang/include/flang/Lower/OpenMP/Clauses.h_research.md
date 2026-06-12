# Research: sources/llvm-project/flang/include/flang/Lower/OpenMP/Clauses.h

## Purpose
`OpenMP/Clauses.h` adapts Fortran parser and semantic objects into LLVM frontend OpenMP typed clause models for lowering.

## Important APIs/Data Structures
- `IdTyTemplate<ExprTy>` identifies OpenMP objects by semantic symbol plus optional designator expression.
- `tomp::type::ObjectT` is specialized for this Fortran object identity.
- `Object`, `ObjectList`, `StylizedInstance`, and many `clause::*` aliases instantiate generic OpenMP clause templates with Fortran expression/type/id types.
- `Clause` extends `tomp::ClauseT` with a parser source location.
- `makeObject`, `makeExpr`, `makeObjects`, `makeClause`, `makeClauses`, and `transferLocations` are conversion helpers.

## Control Flow
Conversion starts from parser objects or clauses, analyzes expressions through `ExpressionAnalyzer`, maps object lists through `makeList`, wraps optional parser fields with `maybeApply`, and returns typed clause variants. Clause source locations are preserved alongside the semantic clause payload but ignored by generic equality.

## Dependencies
The header depends on evaluate expression/type APIs, parser parse-tree nodes, semantic expression/context/symbol APIs, LLVM OpenMP clause templates/enums, and standard optional/type traits utilities.

## Integration Points
OpenMP lowering consumes `List<Clause>` rather than raw parser clauses, allowing common OpenMP clause processing to operate on a typed representation. Reduction processing, privatization, mapper handling, and construct-specific lowering use the aliases declared here.

## Risks
Object equality is symbol-based with designator fallback; derived component cases require designator comparison to distinguish `a%c` from `b%c`. `operator<` orders only by symbol pointer, which is sufficient for some containers but not a full object ordering. `makeExpr` asserts expression analysis succeeds.

## Test/Build Signals
Tests should cover clause conversion for object lists, designators/components, reductions, mappers, iterators, optional fields, and source-location transfer. Build coverage is broad because this header aliases most OpenMP clause template types.

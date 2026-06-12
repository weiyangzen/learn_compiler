# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Clauses.cpp

## Purpose
`Clauses.cpp` converts parser-level OpenMP clauses into Flang's typed lowering representation in `Fortran::lower::omp`. It normalizes parser variants, modifiers, expressions, object lists, reduction identifiers, mappers, iterator specs, and source locations before later clause processors emit MLIR.

## Important APIs/Data Structures
- Public helpers include `makeObject`, `makeObjects`, `getBaseObject`, `makeClause`, `makeClauses`, and `transferLocations`.
- `SymbolAndDesignatorExtractor` extracts a semantic symbol plus optional evaluate designator from analyzed expressions.
- `Object` contains the semantic symbol and optional designator expression used by mapping, dependency, affinity, and data-sharing processors.
- Clause factories under `namespace clause` return typed payloads such as `Map`, `Reduction`, `Depend`, `Defaultmap`, `Schedule`, `Linear`, `To`, `From`, and many empty/incomplete clause marker types.
- Macros `MAKE_EMPTY_CLASS` and `MAKE_INCOMPLETE_CLASS` implement marker factory functions for clauses without payloads or not-yet-complete lowering payloads.

## Control Flow
Parser clauses are lowered by visiting `parser::OmpClause::u` in `makeClause`. Most clause-specific `make` functions extract parser modifiers through semantic OpenMP modifier helpers, convert enums with conversion macros, analyze parser expressions into `SomeExpr`, and convert object lists into typed `ObjectList`. Special cases disambiguate overloaded parser forms: `default` may become `Default` or `Otherwise`, and `depend` may become task `Depend` or `Doacross`.

## Dependencies
The file depends on parser OpenMP parse-tree types, semantic expression analysis, OpenMP modifier utilities, semantic symbols, evaluate expression/designator APIs, LLVM OpenMP clause IDs, and the typed clause definitions in `Clauses.h`.

## Integration Points
`makeClauses` is the bridge from parsed source clauses to all OpenMP lowering logic. `Atomic.cpp`, `ClauseProcessor.cpp`, and decomposition use the typed `List<Clause>` it creates. `getBaseObject` is also used by decomposition and map processing to reason about parent objects for components and array references. `transferLocations` supports synthesized/decomposed clause lists by copying source locations from original clauses when possible.

## Risks
The factory layer assumes semantic analysis has attached valid symbols and rejected illegal combinations. Several clauses are marked unreachable or incomplete, so parsing a clause without downstream support may intentionally fail if it reaches lowering. Object extraction for complex references must keep symbol/designator pairs consistent; incorrect base-object handling would affect map, depend, and data-sharing behavior. OpenMP grammar changes require synchronized updates to modifier extraction and enum conversions.

## Test/Build Signals
Build coverage catches parser/semantic type drift and missing clause factories. Unit-style behavior is tested indirectly by lowering tests: parser clauses should become the expected typed variants, object lists should preserve designators, overloaded `default`/`depend` forms should disambiguate correctly, mapper/iterator modifiers should be represented, and source locations should survive decomposition or synthesized clause transfer.

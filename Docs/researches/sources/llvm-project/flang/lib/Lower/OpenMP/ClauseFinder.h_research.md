# Research: sources/llvm-project/flang/lib/Lower/OpenMP/ClauseFinder.h

## Purpose
`ClauseFinder.h` provides generic utilities for searching the typed OpenMP clause list used by Flang OpenMP lowering. It centralizes "find unique" and "iterate repeatable" logic over `List<Clause>` variants.

## Important APIs/Data Structures
- `ClauseFinder::findClause<T>(begin, end)` scans a clause range and returns the first clause whose variant payload is type `T`.
- `ClauseFinder::findUniqueClause<T>(clauses, source)` returns a pointer to the first payload of type `T` and optionally returns the clause `parser::CharBlock` source.
- `ClauseFinder::findRepeatableClause<T>(clauses, callbackFn)` invokes a callback for every payload of type `T` and returns whether any were found.
- The class operates on `Fortran::lower::omp::List<Clause>` from `Clauses.h`.

## Control Flow
All control flow is linear scanning. `findUniqueClause` performs one scan and returns early. `findRepeatableClause` repeatedly calls `findClause` from the current iterator to the end, invokes the callback on each match, advances past the match, and continues.

## Dependencies
The header depends on `flang/Lower/OpenMP/Clauses.h` for the typed `Clause` representation. It also uses `std::get`, `std::get_if`, callbacks, and `parser::CharBlock` through the included clause definitions.

## Integration Points
`ClauseProcessor` wraps these utilities as private methods, so construct-specific lowering can query typed clauses without duplicating variant-scanning code. Other lowering helpers can also use `ClauseFinder` directly for source-aware clause lookup.

## Risks
`findUniqueClause` does not enforce uniqueness; it returns the first match and relies on parser/semantic validation for duplicate rejection. `findRepeatableClause` copies no data, so callback users must not retain references beyond the clause list lifetime. Linear scans are simple but may become repeated overhead for very clause-heavy constructs.

## Test/Build Signals
Compilation verifies template instantiation against the clause variant types. Behavioral tests should be indirect through clause processors: unique clauses should set one operand/attribute, repeatable clauses should collect all occurrences, and source locations should be preserved when requested.

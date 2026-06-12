# Research: sources/llvm-project/flang/include/flang/Semantics/openmp-dsa.h

## Purpose
Declares the OpenMP data-sharing attribute query used by semantic analysis. It centralizes how a `Symbol`'s OpenMP data-sharing state is recovered from symbol flags.

## Important APIs/Data Structures
The only API is `Symbol::Flags GetSymbolDSA(const Symbol &symbol)`, returning an `EnumSet` of `Symbol::Flag` values. The return type can represent OpenMP flags such as shared, private, firstprivate, lastprivate, linear, reduction, map, and related clause-derived states.

## Control Flow
No implementation appears in this header. Callers pass a resolved symbol and receive a flag set that downstream checks can inspect.

## Dependencies
Depends on `flang/Semantics/symbol.h` for `Symbol` and `Symbol::Flags`. The implementation is expected in the Semantics library.

## Integration Points
Used by OpenMP semantic checks that must reason about a variable's effective data-sharing attribute after resolution and clause processing. It integrates with the symbol flag model defined in `symbol.h`.

## Risks
Because the header hides the filtering policy, callers must know whether returned flags represent only data-sharing attributes or a broader OpenMP subset. Any mismatch between `GetSymbolDSA` and the flags set by clause resolution can produce incorrect diagnostics.

## Test/Build Signals
Build signals come from OpenMP semantic code including this declaration. Tests should cover symbols appearing in OpenMP data-sharing clauses and default data-sharing contexts, ensuring diagnostics reflect the flag classification returned by this API.

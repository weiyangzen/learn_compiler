# Research: sources/llvm-project/flang/lib/Semantics/openmp-dsa.cpp

## Purpose

`openmp-dsa.cpp` implements one helper for OpenMP data-sharing attributes: it retrieves the effective data-sharing attribute flags for a symbol, following host association when the local symbol has no data-sharing flags of its own.

## Important APIs/Data Structures

- `GetSymbolDSA(const Symbol &symbol)` is the only function in the file.
- It considers these `Symbol::Flag` values as OpenMP DSA flags: `OmpPrivate`, `OmpFirstPrivate`, `OmpLastPrivate`, `OmpShared`, `OmpLinear`, and `OmpReduction`.
- It uses `HostAssocDetails` to recurse to the host-associated symbol when the current symbol has no DSA flag set.

## Control Flow

The function builds a mask of OpenMP DSA flags, intersects it with `symbol.flags()`, and returns immediately if any matching flags are present. If none are present and the symbol has `HostAssocDetails`, it recursively calls `GetSymbolDSA` on the associated host symbol. If neither condition applies, it returns an empty `Symbol::Flags` value.

## Dependencies

The implementation depends on `flang/Semantics/openmp-dsa.h`, semantic `Symbol` flag storage, and host association details. It has no parser, evaluation, or LLVM dependencies beyond what the header brings in.

## Integration Points

Callers use this helper where OpenMP lowering or semantic checks need the effective DSA classification of a symbol rather than only the flags attached to the current local symbol. The recursive host-association behavior is important for internal scopes where OpenMP data-sharing decisions were made on an enclosing symbol.

## Risks

- The DSA mask must stay aligned with all OpenMP data-sharing flags represented on `Symbol`; a newly added DSA flag would be ignored until added here.
- Recursive host lookup assumes normal host association chains terminate. Cycles would be a broader semantic symbol invariant violation.
- Returning the first non-empty flag set means local DSA flags override host flags; changing this behavior could affect nested OpenMP region semantics and lowering decisions.

## Test/Build Signals

Useful signals are OpenMP semantic and lowering tests involving nested scopes, host-associated variables, and each DSA class in the mask. Build failures would surface if `Symbol::Flag` names change. Behavioral regressions can appear as wrong privatization, sharing, linear, or reduction handling in later OpenMP semantic checks or lowering.

# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/TypesInternal.h

## Purpose
Defines internal intermediate structures and ranking hints for include-cleaner provider analysis.

## Important APIs/data structures
Defines `SymbolLocation`, enum bitmask `Hints`, template wrapper `Hinted<T>`, and `normalizePath` declaration.

## Control flow
No runtime control flow beyond simple accessors and comparison. `Hinted<T>::operator<` orders values by hint relevance.

## Dependencies
Depends on clang `SourceLocation`, standard-library symbol mapping, LLVM bitmask enum support, and variants.

## Integration points
Shared by `LocateSymbol.cpp`, `FindHeaders.cpp`, `Types.cpp`, and HTML reporting.

## Risks
`Hints` numeric ordering encodes ranking semantics, so changing flag values can alter provider preference. Variant order must match the `SymbolLocation::Kind` enum.

## Test/build signals
Provider ranking behavior is indirectly validated by include-cleaner unit/regression tests.

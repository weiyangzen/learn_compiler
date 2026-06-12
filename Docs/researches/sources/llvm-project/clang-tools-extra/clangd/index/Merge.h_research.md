# Research: sources/llvm-project/clang-tools-extra/clangd/index/Merge.h

## Purpose
Declares symbol merge logic and the composite `MergedIndex` implementation used to overlay fresh dynamic data on larger static data.

## Important APIs/data structures
`mergeSymbol(const Symbol &L, const Symbol &R)` merges same-ID symbols while preferring `L` on conflicts. `MergedIndex` stores raw pointers to dynamic and static `SymbolIndex` instances and implements the full `SymbolIndex` interface.

## Control flow
Construction only stores pointers, allowing derived classes to pass member indexes before use. Query methods are defined in the implementation and generally consult dynamic data first.

## Dependencies
Depends on `Index.h`, which brings in request types and `SymbolIndex`.

## Integration points
Serves as a base for `FileIndex` and as a reusable adapter for live/background/static index combinations.

## Risks
The class does not own its child indexes; callers must ensure the dynamic and static indexes outlive the `MergedIndex`. `mergeSymbol()` output may reference storage from either input symbol.

## Test/build signals
Header-level tests should instantiate `MergedIndex` with fake `SymbolIndex` implementations and verify all virtual methods are overridden and memory estimates sum both children.

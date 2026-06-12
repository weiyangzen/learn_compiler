# Research: sources/llvm-project/flang/lib/Lower/SymbolMap.cpp

## Purpose

This file implements symbol map operations used during lowering to associate Fortran semantic symbols with FIR/HLFIR lowered values. It also provides lookup helpers for scoped symbol stacks, storage descriptors, implied-do variables, and debug printers for symbol/component maps.

## Important APIs/Data Structures

- `SymMap::addSymbol` accepts a `semantics::SymbolRef` and `fir::ExtendedValue`, dispatching each supported extended value variant into the correct symbol-box insertion path.
- `SymMap::lookupSymbol`, `shallowLookupSymbol`, and `lookupOneLevelUpSymbol` search `symbolMapStack` with different scope depths.
- `SymMap::lookupSymbolByName` scans symbols by textual name.
- `SymMap::lookupImpliedDo` searches `impliedDoStack` for active array-constructor implied-do bindings.
- `registerStorage` and `lookupStorage` manage `StorageDesc` entries in `storageMapStack`.
- `SymbolBox::dump`, `ComponentMap::dump`, `SymMap::dump`, and stream operators provide debug output.

## Control Flow

Most lookups canonicalize symbols to `GetUltimate()` unless the symbol has local locality, then search from the innermost map toward the outermost. `shallowLookupSymbol` only checks the current top map, while `lookupOneLevelUpSymbol` skips the innermost map before searching. Storage registration writes into the current storage map and asserts that the stored address exists. Debug printing walks map stacks in lexical order and prints symbol addresses, semantic symbol text, and associated symbol boxes.

## Dependencies

The implementation depends on `flang/Lower/SymbolMap.h` for container and variant definitions, FIR extended value types from the optimizer builder layer, MLIR builtin types, LLVM debug streams, and LLVM reverse/enumerate helpers.

## Integration Points

The symbol map is central to lowering expression addresses, variable references, host association, OpenMP privatization, implied-do lowering, and any code that needs to recover a lowered FIR value from a front-end symbol. The one-level-up lookup is specifically used by code that needs to bypass a host-association or privatized current scope to reach an enclosing binding.

## Risks

Incorrect ultimate-symbol canonicalization can conflate or separate symbols incorrectly, especially for locality-local variables. `lookupSymbolByName` is linear and name-based, so it is only suitable for diagnostics or narrow cases. `addSymbol` fatal-errors on unsupported `ExtendedValue` variants, making variant coverage a maintenance requirement. Storage lookup only checks the current stack frame, so callers must manage storage scopes correctly.

## Test/Build Signals

Useful tests are lowering tests that involve nested scopes, host association, OpenMP private scopes, implied-do constructs, and module variables with aliases. Debug output is covered indirectly by builds and debug-only diagnostics. Build failures usually show up in `flang/lib/Lower` consumers when `ExtendedValue` or `SymbolBox` variants change without corresponding map support.

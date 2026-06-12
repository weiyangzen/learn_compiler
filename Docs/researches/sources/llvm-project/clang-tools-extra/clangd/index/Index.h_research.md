# Research: sources/llvm-project/clang-tools-extra/clangd/index/Index.h

## Purpose
Defines clangd's central symbol-index interface and request/result types. It is the contract implemented by `MemIndex`, `Dex`, `MergedIndex`, `FileIndex`, and project-aware external indexes.

## Important APIs/data structures
Requests include `FuzzyFindRequest`, `LookupRequest`, `RefsRequest`, `ContainedRefsRequest`, and `RelationsRequest`. `ContainedRefsResult` reports outgoing references. `IndexContents` describes per-file coverage for symbols, references, and relations. `SymbolIndex` declares query methods, `indexedFiles()`, and `estimateMemoryUsage()`. `SwapIndex` adds replaceable delegation.

## Control flow
Clients issue typed requests to `SymbolIndex`; implementers synchronously invoke callbacks with non-owning results that must be copied if retained. Boolean returns for fuzzy and reference queries indicate possible truncation due to limits.

## Dependencies
Depends on `Ref`, `Relation`, `Symbol`, and `SymbolID`, plus LLVM `DenseSet`, `unique_function`, and JSON support.

## Integration points
Every index implementation in this group conforms to this header. `MergedIndex` relies on `indexedFiles()` coverage to discard stale static results, and serialization/load paths produce concrete `SymbolIndex` instances.

## Risks
Callbacks expose shallow/non-owning data. `FuzzyFindRequest::operator==` omits `AnyScope`, so equality does not cover all request fields. `ContainedRefsRequest::SupportedRefKinds` is currently limited to call refs.

## Test/build signals
Interface tests should validate request JSON, bitmask operations on `IndexContents`, limit semantics, callback ownership expectations, and consistency across all `SymbolIndex` implementations.

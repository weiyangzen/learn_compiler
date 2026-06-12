# Research: sources/llvm-project/clang-tools-extra/clangd/index/Index.cpp

## Purpose
Implements common index utilities: JSON conversion for fuzzy-find requests and `SwapIndex`, a thread-safe delegating index whose underlying implementation can be atomically replaced.

## Important APIs/data structures
`SwapIndex::reset()` swaps the current `std::shared_ptr<SymbolIndex>` behind a mutex. `snapshot()` captures a shared pointer for safe delegation. `fromJSON()` and `toJSON()` serialize `FuzzyFindRequest` fields including query, scopes, limit, completion restriction, proximity paths, and preferred types.

## Control flow
All `SwapIndex` query methods call `snapshot()` and forward to the captured index so the delegate stays alive for the duration of the call. `reset()` moves out the old index under lock but lets destruction happen after releasing the lock. `indexedFiles()` wraps the delegate's callback while holding a shared pointer alive in the returned lambda.

## Dependencies
Depends on `Index.h`, LLVM JSON support declared there, `StringRef`, limits, mutex/shared pointer semantics.

## Integration points
`FileIndex` uses `SwapIndex` for main-file and preamble indexes. Any dynamic index producer can publish a new index snapshot without blocking readers beyond a short mutex acquisition.

## Risks
The default constructor allows a null index, with a comment requiring `reset()` before use. Delegation assumes snapshots are non-null. JSON parsing uses an `int64_t Limit` and only assigns the optional when it fits in `uint32_t`; malformed or missing fields cause parse failure through `ObjectMapper`.

## Test/build signals
Tests should cover concurrent reset/query lifetime behavior, `indexedFiles()` callback lifetime after reset, and round-trip JSON conversion for `FuzzyFindRequest`.

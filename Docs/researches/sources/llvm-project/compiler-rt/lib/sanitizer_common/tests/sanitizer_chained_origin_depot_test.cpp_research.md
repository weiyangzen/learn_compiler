# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_chained_origin_depot_test.cpp

## Purpose
`sanitizer_chained_origin_depot_test.cpp` tests storage, lookup, deduplication, and statistics for `ChainedOriginDepot`.

## Important APIs/Data Structures
It uses a static `ChainedOriginDepot chainedOriginDepot` and gtests `ChainedOriginDepotBasic`, `Absent`, `ZeroId`, `Same`, `Different`, and `Stats`.

## Control Flow
Tests insert chained origins, verify returned ids and stored `(here_id, prev_id)` pairs, check absent and zero-id lookups, ensure identical chains deduplicate to the same id, ensure different chains receive distinct ids, and inspect depot statistics.

## Dependencies
It depends on `sanitizer_chained_origin_depot.h`, gtest, sanitizer internal definitions, and sanitizer libc helpers.

## Integration Points
Chained origins are used by memory sanitizers to represent origin histories compactly, so this test protects stable id assignment and retrieval.

## Risks
The static depot persists across tests, so tests must avoid assumptions invalidated by previous inserts. The suite validates logical behavior but not high-contention concurrent depot access.

## Test/Build Signals
Runtime signal is the chained-origin gtests passing with correct deduplication, lookup failure semantics, and nonzero statistics after inserts.

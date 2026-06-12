# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_chained_origin_depot.cpp

## Purpose
Implements storage for chained origins, which encode a current stack-depot id plus a link to a previous origin chain. This allows sanitizers such as MemorySanitizer to preserve provenance histories compactly through deduplicated ids.

## Important APIs/Data Structures
- Internal `ChainedOriginDepotDesc { u32 here_id; u32 prev_id; }`: logical key/value payload.
- Internal `ChainedOriginDepotNode`: node adapter used by `StackDepotBase`, with fields `link`, `here_id`, and `prev_id`.
- Static global `StackDepotBase<ChainedOriginDepotNode, 4, 20> depot`: backing hash-consed storage.
- Public methods on `ChainedOriginDepot`:
  `GetStats`
  `Put`
  `Get`
  `LockBeforeFork`
  `UnlockAfterFork`
  `TestOnlyUnmap`

## Control Flow
`Put` packages `{here_id, prev_id}` into a descriptor and inserts or looks it up through `depot.Put`, returning both the resulting id and whether insertion was new. `Get` looks up a stored descriptor by id and splits it back into current and previous ids. The node adapter supplies equality, hashing, validation, storage, loading, and handle lookup hooks expected by `StackDepotBase`. Fork-related methods delegate directly to the depot so the underlying storage can be safely coordinated across fork boundaries.

## Dependencies
- Includes `sanitizer_chained_origin_depot.h`.
- Depends critically on `sanitizer_stackdepotbase.h` for the generic hash-consing storage engine.
- Uses `StackDepotStats` from common sanitizer declarations.

## Integration Points
This file bridges origin-chaining logic to the generic stack depot infrastructure. Consumers typically already have `here_id` values from a stack depot and use this depot to build linked histories without duplicating chain nodes.

## Risks
- The custom Murmur2-style hash is documented as imperfect for the biased id distributions seen in practice; collision-heavy workloads can produce larger buckets and slower inserts/lookups.
- `is_valid` always returns true, so semantic validation of ids is left entirely to callers and the higher-level protocol.
- The storage is global static state; tests and fork-heavy code must manage lifecycle via `LockBeforeFork`, `UnlockAfterFork`, and `TestOnlyUnmap`.

## Test/Build Signals
Important signals include deduplication tests for repeated `{here_id, prev_id}` pairs, retrieval correctness, stats reporting, and fork-safety exercises around the underlying depot lock/unmap hooks. Build success also confirms the node adapter still satisfies the `StackDepotBase` interface contract.

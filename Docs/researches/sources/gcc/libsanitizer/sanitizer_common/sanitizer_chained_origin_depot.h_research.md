# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_chained_origin_depot.h

## Purpose
Declares the public interface for the chained-origin depot, a compact id-based store for linking one stack origin to a previous origin in a chain.

## Important APIs/Data Structures
- `class ChainedOriginDepot` with public operations:
  `GetStats()`
  `Put(u32 here_id, u32 prev_id, u32 *new_id)`
  `Get(u32 id, u32 *other)`
  `LockBeforeFork()`
  `UnlockAfterFork(bool fork_child)`
  `TestOnlyUnmap()`
- Copy construction and assignment are deleted, signaling that the class is just a façade over shared underlying storage rather than an independently copyable container.

## Control Flow
This header contains no runtime logic. It defines the callable surface for code that wants to insert chain nodes, resolve them back into `(here_id, prev_id)` pairs, or coordinate depot state across forks and tests.

## Dependencies
- Includes `sanitizer_common.h` for `u32` and `StackDepotStats`.

## Integration Points
Higher-level origin-tracking code can depend only on this header while the implementation remains coupled to `StackDepotBase`. The fork and test hooks reveal that the depot participates in shared global runtime state, not per-instance storage.

## Risks
- The `Get` method reports the previous link through an out-parameter named `other`; callers need to know the protocol to interpret it as `prev_id`.
- Because the public API is minimal, many invariants are implicit rather than type-checked, especially valid id ranges and reserved sentinel values.

## Test/Build Signals
Header-level validation is mainly through successful linkage with the `.cpp` implementation and any tests that round-trip inserted chains or query `StackDepotStats`.

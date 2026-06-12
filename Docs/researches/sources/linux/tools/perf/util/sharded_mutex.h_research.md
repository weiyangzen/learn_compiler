# Research: sources/linux/tools/perf/util/sharded_mutex.h

## Purpose

This header declares the sharded mutex abstraction: a global pool of mutexes indexed by object hash. It is intended for cases where storing a full mutex in every object is too memory-expensive, but some collision-driven contention is acceptable.

## Important APIs/Data Structures

- `struct sharded_mutex` stores `cap_bits` and a flexible array of `struct mutex` entries sized as `1 << cap_bits`.
- `sharded_mutex__new(size_t num_shards)` and `sharded_mutex__delete(struct sharded_mutex *sm)` manage the pool lifecycle.
- `sharded_mutex__get_mutex(struct sharded_mutex *sm, size_t hash)` returns the shard mutex selected by `hash_bits(hash, sm->cap_bits)`.

## Control Flow

The runtime flow is intentionally small. A caller allocates a pool, computes or already has a stable hash for the protected object, retrieves the shard mutex with `sharded_mutex__get_mutex()`, then uses the returned `struct mutex` with normal mutex operations. The caller deletes the pool once no users remain.

## Dependencies

The header depends on perf's `mutex.h` abstraction and `hashmap.h` for `hash_bits()`. It assumes the implementation in `sharded_mutex.c` allocated the flexible array with a power-of-two capacity matching `cap_bits`.

## Integration Points

This abstraction can be shared by data structures that need object-level synchronization without growing each object by the size of `struct mutex`. Because it returns raw `struct mutex *`, it integrates with existing lock/unlock helpers without a separate wrapper API.

## Risks

- Correctness depends on callers using a stable hash for the object while it is protected.
- Shard collisions can introduce unexpected contention or lock-order hazards if code attempts to lock multiple shard mutexes.
- The returned pointer is invalid after `sharded_mutex__delete()`, and the header does not enforce lifetime.
- Hash quality and shard count directly affect contention behavior.

## Test/Build Signals

- Compile coverage should ensure users include the header with both `mutex.h` and `hashmap.h` available.
- Tests should verify that repeated calls with the same hash return the same mutex and that different hashes map within the allocated shard range.
- Concurrency tests should focus on collision-heavy workloads and multi-lock ordering if consumers lock more than one object at a time.

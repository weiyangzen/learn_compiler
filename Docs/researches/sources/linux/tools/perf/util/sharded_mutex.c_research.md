# Research: sources/linux/tools/perf/util/sharded_mutex.c

## Purpose

This file implements allocation and destruction for `struct sharded_mutex`, a compact pool of mutexes used when per-object mutex storage would be too expensive. Callers hash an object identity to one mutex shard and accept possible contention when different objects collide.

## Important APIs/Data Structures

- `sharded_mutex__new(size_t num_shards)` allocates a sharded mutex pool.
- `sharded_mutex__delete(struct sharded_mutex *sm)` destroys every mutex in the pool and frees the allocation.
- The backing allocation is `sizeof(*result) + sizeof(struct mutex) * (1 << cap_bits)`, where `cap_bits` is the smallest power-of-two bit count that can cover the requested shard count.

## Control Flow

Construction computes the smallest `bits` value such that `1 << bits` is at least `num_shards`, allocates one flexible-array object large enough for that power-of-two shard count, stores `cap_bits`, and initializes each `struct mutex`. Destruction iterates over the same power-of-two count, destroys each mutex, and frees the object.

## Dependencies

The implementation depends on `sharded_mutex.h`, which supplies `struct sharded_mutex`, `struct mutex`, and the inline hash-to-shard lookup. It uses standard `malloc()`/`free()`.

## Integration Points

Code that needs many logical locks can create one `sharded_mutex` and call `sharded_mutex__get_mutex(sm, hash)` from the header to lock the shard for a specific object. The power-of-two capacity matches `hash_bits()` lookup semantics in the header.

## Risks

- `num_shards == 0` produces one shard because `bits` remains zero; callers expecting zero shards may be surprised.
- Very large `num_shards` can overflow `1 << bits` or the allocation size.
- The delete function does not check for `NULL`, so callers must not pass a null pointer.
- Collisions are inherent to the design and can serialize unrelated objects if shard count is too low.

## Test/Build Signals

- Unit-style tests should verify power-of-two rounding, mutex initialization/destruction, and stable lookup distribution through the header helper.
- Stress tests should exercise lock/unlock through many hashes with different requested shard counts.
- Sanitizer builds can catch overflow, invalid deletion, or use-after-free around the flexible array allocation.

# Research: sources/linux/include/linux/blockgroup_lock.h

## Purpose
`blockgroup_lock.h` provides a small hashed spinlock array for per-blockgroup locking, originally used by ext2 and ext3. It trades one lock per group for a cacheline-aligned fixed lock table indexed by block group number.

## Important APIs/Data Structures
- `NR_BG_LOCKS`: one lock on non-SMP builds, or a CPU-scaled power-of-two-derived count on SMP builds.
- `struct bgl_lock`: cacheline-aligned wrapper around `spinlock_t`.
- `struct blockgroup_lock`: array of `struct bgl_lock`.
- `bgl_lock_init()`: initializes every spinlock in the array.
- `bgl_lock_ptr()`: returns the lock selected by `block_group & (NR_BG_LOCKS - 1)`.

## Control Flow
Callers initialize the lock table once, then hash each block group number to a lock before protecting that group's metadata update. The mask-based index relies on `NR_BG_LOCKS` being suitable for bitwise wrapping.

## Dependencies
The header includes `linux/spinlock.h` and `linux/cache.h`. It also relies on `CONFIG_SMP`, `NR_CPUS`, and `ilog2()` availability through included kernel context.

## Integration Points
Filesystem block group metadata code can embed `struct blockgroup_lock` and use `bgl_lock_ptr()` to serialize updates. The cacheline alignment integrates with SMP cache behavior by reducing false sharing between independent lock buckets.

## Risks
Hash collisions serialize unrelated block groups, so very high group counts may still contend. Callers must use the returned lock consistently for the same block group. The lock table count expression must remain compatible with the bitmask indexing assumption.

## Test/Build Signals
Build on SMP and non-SMP configurations. Runtime signals include no lockdep complaints in filesystem metadata paths and acceptable contention under parallel block group allocation or updates.

# Research: sources/linux/lib/bucket_locks.c

## Purpose
`bucket_locks.c` allocates and frees arrays of spinlocks sized for hash-bucket locking.

## Important APIs and Data Structures
- Exported API: `__alloc_bucket_spinlocks()` allocates and initializes the lock array.
- Exported API: `free_bucket_spinlocks()` frees the array.
- Outputs: `spinlock_t *locks` and `locks_mask`, where the mask is `size - 1`.

## Control Flow
Allocation chooses a size based on `max_size`, `cpu_mult`, and possible CPU count, with a smaller synthetic CPU count under lock proving. It allocates the array with `kvmalloc_objs()`, initializes each spinlock, initializes lockdep maps, and returns the lock pointer and mask.

## Dependencies
The file depends on spinlock, lockdep, CPU-count, `kvmalloc`/`kvfree`, and export helpers.

## Integration Points
Hash tables and caches use this helper to create a power-of-two lock table and select locks by hashing with `locks_mask`.

## Risks
- The helper assumes the selected `size` is suitable for a mask; callers should provide power-of-two `max_size`/multipliers or validate behavior.
- `cpu_mult == 0` directly uses `max_size`; a zero `max_size` would produce an underflowed mask.
- Lock class naming and key selection affect lockdep diagnostics across users.

## Test/Build Signals
- Build with and without `CONFIG_PROVE_LOCKING`.
- Tests should verify allocation failure handling, expected mask values, lockdep map setup, and `free_bucket_spinlocks(NULL)` tolerance through `kvfree()`.

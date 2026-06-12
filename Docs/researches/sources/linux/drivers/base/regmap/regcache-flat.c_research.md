# Research: sources/linux/drivers/base/regmap/regcache-flat.c

## Purpose
This file implements the flat regcache backend, which stores register values in a dense array indexed directly by register offset. It also provides a sparse-read variant that distinguishes valid cached entries from absent ones.

## Important APIs/data structures
The main private structure is `struct regcache_flat_data`, containing a validity bitmap and the flexible-array `data[]` holding cached register values.

The backend exports two `struct regcache_ops` instances: `regcache_flat_ops` for legacy dense behavior and `regcache_flat_sparse_ops` for validity-aware reads and region dropping.

## Control flow
`regcache_flat_init()` validates that the register stride is power-of-two encoded through `reg_stride_order` and that `max_register` is known, then allocates the dense cache and validity bitmap.

`regcache_flat_populate()` copies `map->reg_defaults` into the array and marks those indexes valid. If a `reg_default_cb` exists, it fills any remaining valid holes by querying the callback for per-register defaults.

Reads differ by backend flavor. `regcache_flat_read()` returns the slot unconditionally and only warns once if the slot was never marked valid. `regcache_flat_sparse_read()` instead returns `-ENOENT` for invalid entries. Writes update the value and set the validity bit. `regcache_flat_drop()` clears validity bits for a region.

## Dependencies
This code depends on the regmap core’s index helpers and validity semantics from `internal.h`, plus generic bitmap and allocation helpers.

## Integration points
`regcache.c` selects this backend when `map->cache_type` is `REGCACHE_FLAT` or `REGCACHE_FLAT_S`. Sync itself is delegated back to generic helpers in `regcache.c`; this file only provides the storage and basic read/write/drop operations.

## Risks
The flat backend is efficient only when the register space is reasonably bounded and stride-regular. It requires `max_register` and a nonnegative `reg_stride_order`, so irregular layouts cannot use it. The non-sparse read behavior intentionally returns zero-initialized data for uncached registers, which preserves legacy behavior but can mask logic errors.

## Test/build signals
Useful validation targets are dense population from defaults, sparse reads returning `-ENOENT` after `drop`, callback-provided default filling, and warning behavior for uncached reads in the non-sparse backend.

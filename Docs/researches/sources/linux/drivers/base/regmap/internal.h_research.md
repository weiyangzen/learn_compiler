# Research: sources/linux/drivers/base/regmap/internal.h

## Purpose
This header defines the regmap core’s internal structures, cache-backend interface, helper inlines, and internal function prototypes. It is the private contract shared by regmap core and the cache/backend implementation files in this directory.

## Important APIs/data structures
`struct regmap` is the dominant structure. It stores locking mode, bus operations, formatting callbacks, async write state, debugfs state, access policy callbacks and tables, raw read/write hooks, cache configuration, default-register data, patch lists, range-tree state for paged windows, and optional hardware spinlock support.

Other key structures are `struct regmap_format`, `struct regmap_async`, `struct regcache_ops`, `struct regmap_range_node`, `struct regmap_field`, `struct regmap_debugfs_off_cache`, and `struct regmap_ram_data`.

Important helper declarations include `regcache_init()`, `regcache_exit()`, `regcache_sync()`, `regcache_sync_block()`, `regcache_lookup_reg()`, `regcache_sync_val()`, `_regmap_write()`, `_regmap_raw_write()`, and `regmap_get_val_endian()`.

## Control flow
As a header, it does not own runtime control flow, but it defines the extension points that other files call through. Cache backends must implement `regcache_ops` methods such as `init`, `populate`, `read`, `write`, `sync`, and `drop`. Core code uses the inlines like `regmap_get_offset()` and `regcache_get_index_by_order()` to normalize register addressing and cache indexing.

## Dependencies
The header depends on public regmap types from `linux/regmap.h`, device and filesystem types, wait queues, list infrastructure, and optional debugfs support.

## Integration points
Every regmap implementation file in this directory includes this header. It is where the core learns about available cache backends through extern `regcache_*_ops` declarations, and where RAM-backed KUnit-style test maps are declared for consumers.

## Risks
Because `struct regmap` is large and shared across many files, field semantics must remain consistent. Several fields encode locking mode or cache policy indirectly, so misuse creates subtle bugs rather than compile errors. The header also exposes assumptions about cache-word formatting, raw-write capability, and paged register windows that backend code must honor exactly.

## Test/build signals
The strongest signal is that multiple source files in this directory compile only if this contract is coherent. KUnit regmap tests and any backend build exercising flat, rbtree, maple, or RAM caches provide indirect coverage of the structure layout and function contracts declared here.

# Research: sources/linux/fs/ext4/extents_status.h

## Purpose

`extents_status.h` declares the public interface and core data structures for ext4's in-memory extent status cache and pending cluster reservation tree. It defines how extent status bits are encoded into `extent_status.es_pblk`, exposes predicates and storage helpers for status manipulation, and declares APIs implemented by `extents_status.c`.

The header is the contract between extent mapping code, delayed allocation code, FIEMAP/seek support, bigalloc accounting, shrinker registration, and tests.

## Important APIs and Data Structures

- Status bit enum: `ES_WRITTEN_B`, `ES_UNWRITTEN_B`, `ES_DELAYED_B`, `ES_HOLE_B`, `ES_REFERENCED_B`, and `ES_FLAGS`.
- Status masks: `EXTENT_STATUS_WRITTEN`, `EXTENT_STATUS_UNWRITTEN`, `EXTENT_STATUS_DELAYED`, `EXTENT_STATUS_HOLE`, `EXTENT_STATUS_REFERENCED`, `ES_TYPE_MASK`, and `ES_TYPE_VALID()`.
- Encoding constants: `ES_SHIFT` reserves the high bits of `ext4_fsblk_t` for status flags, and `ES_MASK` isolates those encoded high bits.
- `struct extent_status`: RB node plus logical start, length, and encoded physical block/status field.
- `struct ext4_es_tree`: per-inode RB root plus a recently accessed extent pointer.
- `struct ext4_es_stats`: shrinker and cache statistics, including shrunk average, hit/miss counters, scan timings, total object count, and shrinkable object count.
- `struct pending_reservation`: RB node keyed by logical cluster.
- `struct ext4_pending_tree`: RB root for per-inode pending reservations.
- Inline helpers include `ext4_es_status()`, `ext4_es_type()`, `ext4_es_is_written()`, `ext4_es_is_unwritten()`, `ext4_es_is_delayed()`, `ext4_es_is_hole()`, `ext4_es_is_mapped()`, `ext4_es_set_referenced()`, `ext4_es_clear_referenced()`, `ext4_es_is_referenced()`, `ext4_es_pblock()`, `ext4_es_show_pblock()`, `ext4_es_store_pblock()`, and `ext4_es_store_pblock_status()`.

## Control Flow

This header does not implement high-level control flow, but it shapes the control flow of users:

- Callers initialize global caches with `ext4_init_es()` and `ext4_init_pending()`, initialize per-inode trees with `ext4_es_init_tree()` and `ext4_init_pending_tree()`, and tear global state down with the matching exit functions.
- Mapping and allocation paths insert, cache, remove, find, and scan ES ranges through the declared APIs.
- Code that receives an `extent_status` decodes status through inline predicates instead of inspecting encoded bits directly.
- Code that stores a physical block and status must use `ext4_es_store_pblock_status()` so type validity is checked and physical block bits do not overwrite status bits.
- The shrinker lifecycle is managed with `ext4_es_register_shrinker()` and `ext4_es_unregister_shrinker()`, while reporting uses `ext4_seq_es_shrinker_info_show()`.
- Bigalloc pending reservation users query or mutate reservations with `ext4_is_pending()`, `ext4_remove_pending()`, and delayed insertion helpers.

## Dependencies

The header depends on ext4 scalar types such as `ext4_lblk_t` and `ext4_fsblk_t`, Linux RB tree types, `struct inode`, `struct seq_file`, percpu counters, and forward declarations for `struct ext4_sb_info` and `struct ext4_extent`.

The encoding helpers depend on the assumption that `ext4_fsblk_t` has enough high bits to store ES flags while leaving enough low bits for physical block numbers. `extents_status.c` reinforces this with a build-time check during shrinker registration.

## Integration Points

- `extents.c` includes and uses this interface indirectly through ext4 headers to keep the ES cache synchronized with on-disk extent operations.
- Delayed allocation paths use `EXTENT_STATUS_DELAYED` and `ext4_es_insert_delayed_extent()` to create must-keep in-memory extents.
- FIEMAP and seek-style operations use predicates such as `ext4_es_is_delayed()`, `ext4_es_is_hole()`, and `ext4_es_is_unwritten()` when scanning cached status ranges.
- Bigalloc code uses `struct ext4_pending_tree` and pending reservation APIs to avoid expensive on-disk reads when deciding reserved cluster updates.
- The shrinker and proc reporting paths use `struct ext4_es_stats` counters exposed here.

## Risks

- Status type bits are mutually exclusive except `EXTENT_STATUS_REFERENCED`. Callers that combine written, unwritten, delayed, or hole bits violate `ES_TYPE_VALID()` and can corrupt semantic interpretation.
- Because status is packed into `es_pblk`, direct writes to `es_pblk` outside helper functions risk losing either physical block bits or status bits.
- `ext4_es_show_pblock()` maps the all-low-bits sentinel to zero for display. It should not be used where the raw encoded physical block value is required.
- `cache_es` is a raw pointer to an RB-tree entry, so implementations must invalidate or update it when removing or freeing extents.
- Pending reservations are in-memory only. They must be rebuilt or maintained through ES updates and cannot be treated as persistent metadata.
- `ES_AGGRESSIVE_TEST__` is defined in this header, so code including the implementation gets additional consistency-checking behavior unless the build changes that macro.

## Test and Build Signals

- `ES_DEBUG__` toggles `es_debug()` between `printk()` and `no_printk()`.
- `ES_AGGRESSIVE_TEST__` enables additional validation in the implementation against extent or indirect mappings.
- Inline helpers are simple enough to be exercised indirectly by ES insertion, lookup, removal, shrinker, FIEMAP, delayed allocation, and bigalloc tests.
- KUnit exports in the implementation side expose several functions declared here when ext4 KUnit tests are enabled.

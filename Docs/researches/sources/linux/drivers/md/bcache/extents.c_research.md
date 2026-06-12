# Research: sources/linux/drivers/md/bcache/extents.c

## Purpose
`extents.c` defines key operation policies for bcache btree pointer keys and leaf extent keys. It validates pointer ranges, formats keys for diagnostics, resolves overlapping extent insertions, updates dirty-sector accounting, detects stale/bad pointers, and merges adjacent extents.

## Important APIs/Data Structures
- Exports `bch_extent_to_text()` for human-readable key formatting.
- Exports `__bch_btree_ptr_invalid()` and `__bch_extent_invalid()` for direct pointer/extent validation.
- Defines `const struct btree_keys_ops bch_btree_keys_ops` for interior btree pointers.
- Defines `const struct btree_keys_ops bch_extent_keys_ops` for leaf extent keys with sort, fixup, insert, validation, bad-key, merge, and text callbacks.
- Uses `struct btree_iter`, `struct btree_iter_set`, `struct btree_keys`, and bcache `struct bkey` pointer fields.

## Control Flow
- Shared pointer validation checks each available pointer for bucket bounds, bucket offset overflow, stale generation, missing pointers, null keys, and zero-sized keys.
- Btree pointer operations reject dirty/no-pointer/invalid metadata keys and can perform expensive bucket-mark consistency checks when debug checks are enabled.
- Extent sort comparison orders by start key and then by in-memory set age so overlapping keys are processed newest-to-oldest.
- `bch_extent_sort_fixup()` walks the heap iterator and trims or splits overlapping older extents while preserving a temporary key when a split remainder must be emitted.
- `bch_extent_insert_fixup()` scans overlapping existing extents, validates optional replace-key subsets, splits or cuts old extents around the inserted key, fixes invalidated bset search data, and adjusts dirty sector accounting.
- Extent bad-key checks reject unavailable or stale pointers, report stale dirty pointers, and optionally validate GC marks/priority under `bucket_lock`.
- Extent merge requires mergeable adjacent physical pointers in the same buckets, handles checksum combination, caps keys at `USHRT_MAX`, and extends the left key.

## Dependencies
- Internal headers: `bcache.h`, `btree.h`, `debug.h`, `extents.h`, and `writeback.h`.
- Uses bset and bkey helpers for comparisons, cuts, inserts, iterator advancement, and written-key detection.
- Uses cache/bucket helpers such as `PTR_BUCKET_NR()`, `PTR_BUCKET()`, `PTR_OFFSET()`, `ptr_available()`, `ptr_stale()`, and GC mark macros.
- Dirty accounting flows through `bcache_dev_sectors_dirty_add()`.

## Integration Points
- `btree.c` selects `bch_extent_keys_ops` for leaf nodes and `bch_btree_keys_ops` for interior nodes during node initialization.
- Debugfs dumping and verification use `bch_extent_to_text()` for readable key output.
- Journal marking and btree GC call direct extent validation to avoid marking corrupt/stale keys.
- Request insertion relies on extent insert fixup for overwrite invalidation, replacement collision detection, dirty accounting, and cache miss replacement behavior.

## Risks
- Overlap/cut logic is subtle and must preserve non-overlap invariants across written and unwritten bsets.
- Replace-key verification depends on exact header and pointer arithmetic; false positives create replacement collisions and false negatives risk stale index updates.
- Dirty-sector accounting must mirror every extent shrink/split/insert or writeback state becomes wrong.
- Expensive validation uses opportunistic `mutex_trylock()`, so some consistency problems are intentionally best-effort.
- Extent merge with checksums and pointer offsets must maintain bucket boundaries and key-size limits.

## Test/Build Signals
- Compile-time signal is correct construction of `btree_keys_ops` callbacks against bset interfaces.
- Runtime signals include cache bugs for invalid pointers/extents, btree bugs for inconsistent GC marks, and stale dirty pointer logs.
- Functional tests should cover overwrites, partial replacements, dirty writeback extents, checksum extents, stale-generation rejection, and adjacent extent merging.

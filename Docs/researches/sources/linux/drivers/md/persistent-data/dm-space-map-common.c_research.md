# Research: sources/linux/drivers/md/persistent-data/dm-space-map-common.c

## Purpose
This file implements the shared low-level disk format for space maps. It tracks block reference counts using bitmap blocks for counts 0-2 and a btree overflow for counts above 2.

## Important APIs/data structures
Validators protect metadata index and bitmap blocks. `ll_disk` is the central low-level state. `disk_index_entry`, `disk_metadata_index`, `disk_sm_root`, and `disk_bitmap_header` define disk structures. Public low-level APIs include `sm_ll_extend`, lookup, find-free, insert, inc, dec, commit, and create/open for metadata and disk variants.

## Control flow
Extend allocates bitmap blocks and saves index entries. Lookup reads the bitmap and optionally the overflow btree. Insert/inc/dec shadow bitmap blocks, update two-bit counts, adjust `nr_free` and `nr_allocated`, and insert/remove overflow btree entries as counts cross 2/3. Commit writes changed metadata index or cached disk index entries.

## Dependencies
It depends on `dm-space-map-common.h`, `dm-transaction-manager.h`, `dm-btree-internal.h`, and `dm-persistent-data-internal.h`.

## Integration points
`dm-space-map-disk.c` and `dm-space-map-metadata.c` wrap this low-level implementation behind `dm_space_map`.

## Risks
Reference count transitions must keep bitmap, overflow tree, free counts, and cache dirty state synchronized. Error paths around shadowing and overflow leaf updates are high risk. Metadata and disk index modes have different commit behavior.

## Test/build signals
Tests should cover all refcount transitions, overflow insert/remove, free-block discovery, index cache writeback, metadata index checksums, disk root open/create, and range inc/dec across bitmap boundaries.

# Research: sources/linux/fs/nilfs2/bmap.c

## Purpose
`bmap.c` implements the common NILFS2 block mapping layer over direct and btree map implementations. It serializes access with a read/write semaphore, dispatches through the `nilfs_bmap_operations` table, translates virtual block numbers through the DAT when needed, converts between direct and btree representations, tracks dirty state, and initializes bmap state from on-disk inodes.

## Important APIs/Data Structures
- Public lookup APIs include `nilfs_bmap_lookup_at_level`, `nilfs_bmap_lookup`, and `nilfs_bmap_lookup_contig`.
- Mutation APIs include `nilfs_bmap_insert`, `nilfs_bmap_delete`, `nilfs_bmap_truncate`, and `nilfs_bmap_clear`.
- Segment-construction and GC-facing APIs include `nilfs_bmap_propagate`, `nilfs_bmap_lookup_dirty_buffers`, `nilfs_bmap_assign`, `nilfs_bmap_mark`, `nilfs_bmap_data_get_key`, `nilfs_bmap_find_target_seq`, and `nilfs_bmap_find_target_in_group`.
- Persistence and lifecycle APIs include `nilfs_bmap_read`, `nilfs_bmap_write`, `nilfs_bmap_init_gc`, `nilfs_bmap_save`, and `nilfs_bmap_restore`.
- Internal helpers `nilfs_bmap_do_insert`, `nilfs_bmap_do_delete`, and `nilfs_bmap_do_truncate` manage representation conversion and repeated deletion.
- Static lock-class keys distinguish DAT and metadata-file bmap semaphore classes for lockdep.

## Control Flow
Lookup takes the bmap semaphore for reading, dispatches to `bop_lookup`, and translates virtual block numbers through the DAT when `NILFS_BMAP_USE_VBN` is true. Insert and delete take the semaphore for writing, ask the active implementation whether conversion is needed, gather existing records, and switch between direct and btree formats when thresholds are crossed. Truncate repeatedly deletes the current last key until all keys at or above the requested key are removed.

Dirty propagation, assignment, and marking are thin synchronized wrappers around implementation callbacks. Initialization copies raw inode bmap data, sets pointer type based on special inode number, sets lockdep class for DAT or metadata bmaps, initializes allocation hints, and calls either `nilfs_btree_init` or `nilfs_direct_init` depending on the on-disk large-map flag.

## Dependencies
This file depends on kernel inode, semaphore, string, errno, and buffer-head infrastructure. Local dependencies include `nilfs.h`, `bmap.h`, `btree.h`, `direct.h`, `btnode.h`, `mdt.h`, `dat.h`, and `alloc.h`. It calls DAT translation and allocation-target helpers, direct/btree conversion routines, and NILFS error reporting.

## Integration Points
- File and metadata inode code use bmap lookup/insert/delete/truncate to map logical keys to physical or virtual block pointers.
- Segment construction uses propagate, dirty-buffer lookup, assign, and mark to relocate and commit blocks.
- DAT integration translates virtual block numbers and supplies group-based allocation targets.
- `alloc.c` uses `nilfs_bmap_last_key` to count descriptor blocks for persistent allocator capacity.
- Direct and btree implementations provide the operation tables installed by `nilfs_direct_init`, `nilfs_btree_init`, and `nilfs_btree_init_gc`.

## Risks
- A `-EINVAL` from implementation lookup is treated as metadata corruption and converted to `-EIO`; implementation callbacks must reserve `-EINVAL` for truly broken bmaps.
- Representation conversion must preserve all records and update the large-map flag consistently.
- DAT translation failures for existing VBN records are treated as corruption, so DAT and bmap updates must be transactionally coherent.
- Lock ordering is sensitive because bmaps can belong to DAT, metadata files, ordinary files, or GC paths.
- Save/restore copies only raw map data, last allocation hints, and state; callers must understand which fields are intentionally excluded.

## Test/Build Signals
- Build coverage comes from `CONFIG_NILFS2_FS` through `bmap.o` plus direct and btree objects.
- Runtime validation should cover direct-map insert/delete, conversion to btree and back, lookup of physical and virtual block pointers, truncate, DAT translation failure handling, dirty propagation, segment assignment, GC bmap initialization, and save/restore rollback.
- Filesystem recovery and garbage-collection tests are especially useful because they exercise bmap/DAT consistency.

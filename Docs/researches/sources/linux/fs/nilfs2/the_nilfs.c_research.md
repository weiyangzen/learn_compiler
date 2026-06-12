# Research: sources/linux/fs/nilfs2/the_nilfs.c

## Purpose
This file manages the shared `struct the_nilfs` object for a NILFS2 block device. It allocates and destroys the shared object, reads and validates superblocks, loads the latest super root and metadata files, performs mount-time recovery, manages disk-layout fields, computes segment/free-space state, issues discards, and maintains the red-black tree of mounted checkpoint roots.

## Important APIs and Data Structures
- `alloc_nilfs()` initializes `struct the_nilfs` locks, lists, counters, checkpoint tree, and default superblock update frequency.
- `destroy_nilfs()` releases loaded superblock buffer heads and frees the object.
- `init_nilfs()` reads superblocks, validates features and block size, stores disk layout, initializes log cursor fields, and marks the object initialized.
- `load_nilfs()` searches for the latest super root, loads DAT/CPFILE/SUFILE inodes, creates sysfs device entries, and performs recovery when the filesystem is not clean.
- `nilfs_set_last_segment()`, `nilfs_store_log_cursor()`, and segment helpers update or derive log cursor state.
- `nilfs_find_or_create_root()`, `nilfs_lookup_root()`, and `nilfs_put_root()` own mounted checkpoint roots and their sysfs snapshot groups.

## Control Flow
Initialization starts with `alloc_nilfs()`, then `init_nilfs()` sets a minimum block size, reads primary and secondary superblocks, chooses the newest valid one, validates compatibility, reloads at the filesystem block size if needed, stores layout constraints, and initializes the log cursor from the selected superblock. `load_nilfs()` then scans for a valid super root. If the latest position is unusable, it can fall back to the spare superblock, restore cursor state, and retry. After metadata files are read, sysfs device groups are created. If the filesystem was not clean, recovery may temporarily clear read-only mode, salvage orphan logs, mark the filesystem clean, and update the superblock.

Checkpoint roots are looked up under `ns_cptree_lock`. Creation allocates a `nilfs_root`, inserts it into the tree, and creates the snapshot sysfs group. Release decrements the refcount; the last put erases the rb-node, deletes the sysfs group, drops `ifile`, and frees the root.

## Dependencies
The file depends on Linux block-device, buffer-head, slab, backing-dev, crc32, log2, rbtree, and discard/flush APIs. It depends on NILFS internals from `nilfs.h`, `segment.h`, `alloc.h`, `cpfile.h`, `sufile.h`, `dat.h`, and `segbuf.h`, including superblock readers, super-root search, recovery, metadata-file readers, segment range helpers, and sysfs hooks.

## Integration Points
Mount code uses `alloc_nilfs()`, `init_nilfs()`, and `load_nilfs()` to prepare a NILFS instance for use by one or more mount points. Segment constructor and cleaner code use segment counters, dirty block counters, `nilfs_near_disk_full()`, `nilfs_discard_segments()`, and cursor helpers. Sysfs integration occurs when `load_nilfs()` creates device groups and checkpoint-root management creates snapshot groups.

## Risks
Superblock selection and fallback must preserve consistency between `ns_sbh[]`, `ns_sbp[]`, block size, CRC seed, write time, protected sequence, and cursor state. Recovery on read-only mounts temporarily changes `sb->s_flags`; every exit path must restore the original flags. `nilfs_find_or_create_root()` inserts a root before creating the sysfs group; if sysfs creation fails, the local allocation is freed without an rb-tree erase in the shown code path, so callers and maintainers must be careful around that failure path. Discard batching assumes sorted or adjacent segment numbers for maximal coalescing.

## Test/Build Signals
Useful build signals include compiling NILFS2 with block discard, sysfs, and metadata-file support. Runtime signals include mounting clean and unclean images, fallback from a bad primary superblock to a spare, recovery on writable media, rejection of unsupported features/block sizes/layouts, visible sysfs device groups after load, successful checkpoint root create/drop, and discard calls over adjacent and non-adjacent segments.

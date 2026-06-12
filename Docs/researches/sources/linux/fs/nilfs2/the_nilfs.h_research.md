# Research: sources/linux/fs/nilfs2/the_nilfs.h

## Purpose
This header defines the central NILFS2 per-device state object, mounted checkpoint root object, state flags, mount-option helpers, inline segment helpers, and exported function prototypes used across the NILFS2 implementation.

## Important APIs and Data Structures
- `struct the_nilfs` holds global state for one NILFS device: block device pointers, superblock buffers, mount state, segment cursor fields, dirty counters, metadata inodes, checkpoint rb-tree, dirty/GC inode lists, mount options, disk layout values, and sysfs kobjects.
- `struct nilfs_root` represents a mounted checkpoint or the current checkpoint. It stores checkpoint number, rb-tree node, refcount, metadata inode, inode/block counters, and snapshot sysfs kobject.
- `THE_NILFS_FNS()` generates flag setters, clearers, and testers for initialization, discontinuity, GC, dirty-superblock, and purge states.
- Inline helpers calculate superblock update timing, superblock flip cadence, segment ranges, segment numbers from block numbers, last checkpoint number, active segment tests, and device flush behavior.
- Prototypes expose initialization, loading, free-space, discard, checkpoint-root, and superblock fallback operations implemented in `the_nilfs.c`.

## Control Flow
The header supplies inline operations that other NILFS code calls during mount, segment construction, cleanup, and checkpoint management. State transitions are mostly bit operations on `ns_flags`, updates to segment cursor fields, or read-only calculations from disk layout fields. `nilfs_flush_device()` checks the barrier mount option and `ns_flushed_device`, publishes the flag with a write memory barrier, then issues a block-device flush.

## Dependencies
It includes Linux types, buffer-head, rbtree, fs, block-device, backing-dev, slab, and refcount headers. It forward-declares `struct nilfs_sc_info` and `struct nilfs_sysfs_dev_subgroups`, tying it to segment-constructor and sysfs implementation files without forcing those headers into every consumer.

## Integration Points
Most NILFS2 source files include this header directly or through `nilfs.h` to access the shared device state. `sysfs.c` uses embedded kobjects and subgroup pointers. Segment allocation and cleaner code use segment range and active-segment helpers. Mount and recovery code use the initialization and load prototypes. Snapshot/checkpoint code uses `nilfs_root` and root reference helpers.

## Risks
`struct the_nilfs` is a broad shared-state structure with multiple locking domains: `ns_sem`, `ns_segctor_sem`, `ns_last_segment_lock`, `ns_cptree_lock`, and `ns_inode_lock`. Consumers must use the correct lock for each field. Inline helpers such as `nilfs_segment_is_active()` read segment fields without locking and must be used only in contexts where the caller already has the right protection or tolerates races. `nilfs_flush_device()` intentionally treats non-`-EIO` flush errors as success, which is a semantic decision callers must understand.

## Test/Build Signals
Compile-time signals include consumers agreeing on `struct the_nilfs` layout and prototype signatures. Runtime signals include correct mount initialization, segment cursor movement, root reference accounting, clean superblock update timing, barrier flush behavior, and sysfs object lifetime for embedded kobjects.

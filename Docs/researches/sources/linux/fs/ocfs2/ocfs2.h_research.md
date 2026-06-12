# Research: sources/linux/fs/ocfs2/ocfs2.h

## Purpose
`ocfs2.h` is the central in-kernel OCFS2 runtime header. It defines the in-memory superblock, lock resources, metadata cache representation, mount/recovery/local-allocation states, journal trigger types, feature helpers, link-count helpers, block/cluster conversion helpers, and little-endian bitmap helpers used across OCFS2 implementation files.

## Important APIs/Data Structures
- `struct ocfs2_super` is the main per-mounted-filesystem state: Linux superblock pointer, root/system inodes, slot information, feature bits, mount options, journal/recovery state, local allocation state, cluster connection and lock resources, workqueues, truncate log state, orphan scan state, xattr/refcount state, and file-check sysfs state.
- `struct ocfs2_lock_res` represents a distributed lock resource, including lock name, type, holder counts, requested/blocking levels, AST/unlock actions, flags, wait queue, lock status block, debug linkage, and optional statistics.
- `struct ocfs2_caching_info` stores metadata buffer cache state either in a small inline array or an rb-tree.
- `struct ocfs2_node_map`, `struct ocfs2_orphan_scan`, `struct ocfs2_dlm_debug`, and `struct ocfs2_alloc_stats` capture cluster node sets, orphan scanning state, DLM debug tracking, and allocation counters.
- `enum ocfs2_mount_options`, `enum ocfs2_recovery_state`, `enum ocfs2_local_alloc_state`, and lock action enums define core runtime state machines.
- Inline helpers cover feature checks (`ocfs2_supports_inline_data()`, `ocfs2_supports_indexed_dirs()`, etc.), readonly/emergency checks, cluster stack identification, link-count encoding, block/cluster/byte/page conversions, and unaligned bitmap access.

## Control Flow
This header has no top-level control flow, but its inline functions encode common decisions. Feature helpers test `ocfs2_super` feature fields to select sparse allocation, unwritten extents, append-DIO, inline data, xattrs, metadata ECC, indexed directories, discontiguous block groups, refcount trees, local mount, slot map format, and cluster stack flavor.

Readonly helpers serialize flag access with `osb_lock`. Link-count helpers combine or split low/high link-count fields in `struct ocfs2_dinode`. Conversion helpers derive blocks, clusters, bytes, sectors, page indices, and alignment boundaries from superblock blocksize and cluster-size shifts. Bitmap helpers wrap little-endian bit operations and adjust unaligned bitmap addresses.

## Dependencies
This file includes Linux locking, waitqueue, list, rb-tree, workqueue, kref, mutex, lockdep, and JBD2 headers. It depends on OCFS2 headers for stack glue, on-disk formats (`ocfs2_fs.h`), lock IDs (`ocfs2_lockid.h`), ioctl ABI (`ocfs2_ioctl.h`), blockcheck stats, reservations, and filecheck support.

## Integration Points
- Most OCFS2 C files include this header for `OCFS2_SB()`, `struct ocfs2_super`, feature helpers, and conversion utilities.
- DLM glue uses `struct ocfs2_lock_res` and lock flags/actions.
- Journal code uses `ocfs2_journal_access_func`, `struct ocfs2_triggers`, and trigger type enums.
- Allocation, directory, inode, xattr, quota, recovery, and orphan paths read fields from `struct ocfs2_super`.
- Disk-format helpers in `ocfs2_fs.h` are layered under this runtime header.

## Risks
- `struct ocfs2_super` is a high-fanout structure. Field ownership and locking rules matter; unsynchronized access to flags, recovery state, local allocation state, or lock lists can produce cluster-wide races.
- Conversion helpers assume valid blocksize/cluster-size shifts; corrupt mount state would cascade into allocator and I/O calculations.
- Link-count helpers must stay aligned with `ocfs2_dinode` disk layout, especially indexed-directory high link counts.
- Metadata cache representation changes affect journaling and buffer uptodate logic across the filesystem.

## Test/Build Signals
- Build signals include broad compilation of OCFS2 because this header is included everywhere; mismatches surface as type, enum, macro, or inline-helper errors.
- Runtime signals include successful mount option parsing, feature detection, local and clustered mounting, lock acquisition/downconversion, metadata caching, allocation alignment, link-count persistence, and recovery/orphan scan operation.

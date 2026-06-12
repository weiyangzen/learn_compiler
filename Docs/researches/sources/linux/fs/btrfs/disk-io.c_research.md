# Research: sources/linux/fs/btrfs/disk-io.c

## Purpose
`disk-io.c` is the Btrfs filesystem lifecycle and metadata I/O hub. It validates and reads tree blocks and superblocks, initializes `btrfs_fs_info`, loads roots and block groups during mount, starts cleaner/transaction threads and workqueues, writes superblocks during commits, and coordinates shutdown or transaction-error cleanup.

## Important APIs/Data Structures
- Public mount/lifecycle APIs: `open_ctree()`, `close_ctree()`, `btrfs_start_pre_rw_mount()`, `btrfs_check_features()`, `btrfs_init_fs_info()`, and `btrfs_free_fs_info()`.
- Tree-block I/O APIs: `read_tree_block()`, `btrfs_read_extent_buffer()`, `btrfs_validate_extent_buffer()`, `btrfs_buffer_uptodate()`, `btree_csum_one_bio()`, and `btrfs_mark_buffer_dirty()`.
- Root APIs: `btrfs_read_tree_root()`, `btrfs_insert_fs_root()`, `btrfs_get_fs_root()`, `btrfs_get_new_fs_root()`, `btrfs_get_fs_root_commit_root()`, `btrfs_global_root_insert()`, `btrfs_global_root_delete()`, `btrfs_csum_root()`, `btrfs_extent_root()`, `btrfs_put_root()`, and `btrfs_free_fs_roots()`.
- Commit/shutdown APIs: `write_all_supers()`, `btrfs_commit_super()`, `btrfs_cleanup_dirty_bgs()`, `btrfs_cleanup_one_transaction()`, `btrfs_btree_balance_dirty()`, and `btrfs_btree_balance_dirty_nodelay()`.
- Core state includes `struct btrfs_fs_info`, `struct btrfs_root`, `struct extent_buffer`, `struct btrfs_super_block`, `struct btrfs_transaction`, device lists, radix trees for fs roots, and rbtrees for global roots.

## Control Flow
Tree-block reads allocate or find an `extent_buffer`, submit metadata reads, retry alternate mirrors on failure, validate checksum/fsid/level/transid/first-key/owner, and repair a failed mirror after a successful retry. Tree-block writes checksum and validate dirty metadata before bio submission; dirty marking asserts transaction generation and tree write locks.

Mount begins in `open_ctree()`: initialize counters and fs_info, allocate core roots and the btree inode, read and checksum the primary superblock, validate superblock fields and feature flags, parse cache settings/options, allocate compression workspaces and workqueues, load the system/chunk arrays and chunk root, load important roots and global roots, verify devices/extents, initialize zoned/dev-replace/sysfs/space-info/block-group state, start cleaner and transaction kthreads, replay the log when required, load the default fs tree, and for writable mounts run pre-RW cleanup/recovery and resume async discard.

Writable-prep flow in `btrfs_start_pre_rw_mount()` handles free-space-tree rebuild/delete/create, removes orphan free-space entries, finds orphan roots, runs orphan cleanup, recovers relocation, resumes balance/dev-replace/qgroup rescan, and creates the UUID tree if needed.

Commit-side super writes flow through `write_all_supers()`: optionally flush all writeable metadata devices, update backup roots, fill a per-device `dev_item`, validate the superblock to be written, submit mirrored superblock bios, then wait for completion and abort if errors exceed tolerance.

Shutdown in `close_ctree()` sets closing flags, stops reclaim/cleaner activity in a strict order, waits for qgroup/uuid/balance/dev-replace/scrub/defrag, handles error cleanup, flushes workqueues that can create delayed iputs or ordered completions, cancels reclaim and discard, commits the final super on writable non-shutdown filesystems, stops kthreads, removes sysfs, frees roots/block groups/workqueues/inode pages, and releases mapping state.

## Dependencies
- Linux VFS/block-layer facilities: superblock, inode/address-space operations, folios, bios, block flush/FUA, kthreads, workqueues, radix/xarray/rbtree, percpu counters, mutexes, semaphores, and wait queues.
- Btrfs subsystems included directly: transactions, delayed inodes, metadata bio, tree logging, free-space cache/tree, dev replace, RAID56, sysfs, qgroups, compression, tree checker, block groups, discard, space info, zoned mode, subpage support, extent/root trees, defrag, uuid tree, relocation, scrub, and super helpers.
- On-disk format helpers from accessor APIs are used for superblock, root item, inode item, device item, and tree header fields.

## Integration Points
- `super.c` and mount/remount code use `open_ctree()`, `close_ctree()`, `btrfs_start_pre_rw_mount()`, and feature checks.
- Transaction code calls super commit/write helpers and dirty metadata balancing.
- Extent I/O and metadata bio code use validation/checksum helpers.
- Export, backref, qgroup, relocation, tree-log, and inode paths use the root lookup/lifetime APIs.
- Discard, free-space, block-group, dev-replace, zoned, scrub, sysfs, and qgroup subsystems are all started or stopped here.

## Risks
- Mount error labels must unwind exactly the resources already initialized; ordering mistakes can leak roots, leave kthreads running, or access freed workers.
- Metadata validation has strict corruption semantics; weakening checksum, fsid, transid, owner, or level checks can mount damaged trees.
- Root lifetime is shared across fs_info pointers, radix tree entries, global-root rbtrees, temporary commit-root reads, and anonymous devices.
- Shutdown ordering is highly coupled to delayed iputs, ordered extents, cleaner/transaction kthreads, and reclaim workers; reordering can deadlock or cause use-after-free.
- Superblock writes must respect barriers, mirrored locations, primary-copy failure handling, and device-degradability limits.

## Test/Build Signals
- Build signals include prototypes in `disk-io.h`, address-space ops, exported root APIs, and all subsystem initialization calls resolving.
- Mount tests should cover readonly and read-write mounts, log replay, backup-root fallback, unsupported feature handling, missing/degraded devices, and free-space-tree transitions.
- Runtime signals include tree-block checksum validation errors, superblock write error accounting, clean kthread shutdown, no leaked roots/extent buffers under debug, and no dirty metadata/ordered/delalloc counters at unmount.

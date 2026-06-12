# Research: sources/linux/fs/btrfs/btrfs_inode.h

## Purpose

`btrfs_inode.h` declares the in-memory Btrfs inode wrapper, inode runtime flags, inline helpers, inode lifecycle APIs, delalloc/writeback interfaces, checksum helpers, encoded I/O interfaces, directory/subvolume helpers, and inode locking APIs. It connects VFS `struct inode` behavior to Btrfs-specific roots, extent maps, extent state trees, metadata reservations, delayed nodes, logging state, ordered extents, and file/directory accounting.

The file is a header-only contract in this work item; implementation is in other source files not researched here.

## Important APIs and Data Structures

- `BTRFS_DIR_START_INDEX` defines the first real directory index after `.` and `..`.
- Runtime flag enum values mark inode state such as flush-on-close, dummy inode, defrag in progress, async extents, full fsync needed, xattr/capability absence, no-delalloc-flush context, verity in progress, free-space inode, COW write error, and root-stub directory inodes.
- `struct btrfs_inode` embeds:
  - `root`: owning subvolume/root.
  - `objectid` on 32-bit systems to avoid VFS inode number truncation.
  - compression/defrag policy fields.
  - `lock`: protects transaction/logging counters, delalloc/csum/defrag byte counters, disk size, outstanding extents, and byte accounting.
  - `extent_tree`: cached logical-to-physical extent maps.
  - `io_tree`: range state for dirty/locked/etc. file ranges.
  - optional `file_extent_tree`: tracks file extent item coverage when needed for size accounting.
  - `log_mutex`: serializes inode tree-log work.
  - `outstanding_extents`: estimated extent item pressure for metadata reservation.
  - ordered extent tree fields and `delalloc_inodes` list linkage.
  - transaction/log fields: `generation`, `last_trans`, `logged_trans`, `last_sub_trans`, `last_log_commit`.
  - unions that reuse fields for regular-file and directory-specific counters, such as `delalloc_bytes` versus `first_dir_index_to_log`, `new_delalloc_bytes` versus `last_dir_index_offset`, and `defrag_bytes` versus relocation block group start.
  - directory/unlink/reflink/root-stub metadata.
  - inode flags split into incompatible and read-only compatible halves.
  - embedded `struct btrfs_block_rsv block_rsv`.
  - delayed node, creation time, delayed iput list, mmap lock, and embedded VFS inode.
- `struct btrfs_new_inode_args` carries input and prepared output for new inode creation, including ACLs and fscrypt name state.
- `enum btrfs_ilock_type` defines shared, trylock, and mmap locking mode bits.

Important inline helpers:

- `BTRFS_I()` converts VFS inode pointers to `struct btrfs_inode` with const preservation.
- `btrfs_ino()` returns the correct 64-bit inode number, using `objectid` on 32-bit systems except root stubs.
- `btrfs_get_inode_key()` and `btrfs_set_inode_number()` convert between inode identity and Btrfs keys/VFS inode numbers.
- `btrfs_i_size_write()` updates VFS size and `disk_i_size` together.
- `btrfs_is_free_space_inode()` and `is_data_inode()` classify special inode types.
- `btrfs_mod_outstanding_extents()` updates extent item pressure and emits a tracepoint except for free-space inodes.
- `btrfs_set_inode_last_sub_trans()` records writes against the current log transaction.
- `btrfs_set_inode_full_sync()` marks full fsync required and pessimistically updates `last_reflink_trans`.
- `btrfs_inode_in_log()` checks whether the inode is already logged for a generation.
- `btrfs_inode_can_compress()` rejects compression for NODATACOW/NODATASUM inodes.
- Lock/mapping helpers assert inode locking and configure stable writes or folio order.

Declared APIs cover checksum verification, NOCOW decisions, delalloc list management, directory lookup/link/unlink, subvolume deletion, truncation, delalloc range setup/clearing/merging/splitting, inode allocation/destruction, iget/get extent, inode update/orphan handling, delayed iputs, preallocation, writeback COW fixup, encoded reads/writes, inode locking, byte accounting, clean range assertions, allocation hints, and I/O extent-map creation.

## Control Flow

The header organizes inode operations around state transitions. New inode creation uses `btrfs_new_inode_prepare()`, `btrfs_create_new_inode()`, and `btrfs_new_inode_args_destroy()`, with `struct btrfs_new_inode_args` carrying ACL and fscrypt preparation between phases. Lookup and identity flow through `btrfs_lookup_dentry()`, `btrfs_iget_path()`, `btrfs_iget()`, and the key/ino inline helpers.

Write paths update subtransaction state with `btrfs_set_inode_last_sub_trans()`, mark ranges delalloc with `btrfs_set_extent_delalloc()`, update delalloc extent counters through the set/clear/merge/split callbacks, and eventually run ranges through `btrfs_run_delalloc_range()`. Extent maps are retrieved or created with `btrfs_get_extent()` and `btrfs_create_io_em()`, while NOCOW eligibility is queried through `can_nocow_extent()`.

Fsync/logging state is coordinated by `log_mutex`, `last_trans`, `logged_trans`, `last_sub_trans`, `last_log_commit`, `last_reflink_trans`, and flags such as `BTRFS_INODE_NEEDS_FULL_SYNC`, `BTRFS_INODE_COPY_EVERYTHING`, `BTRFS_INODE_NO_XATTRS`, and `BTRFS_INODE_COW_WRITE_ERROR`. Inline helpers provide the cheap state updates and checks used by implementation files.

Directory and subvolume operations use directory index counters, unlink transaction tracking, root-stub handling, and explicit APIs for link, unlink, delete subvolume, and set inode index.

Lifecycle and reclaim operations flow through allocation/destruction APIs, eviction/drop hooks, orphan add/cleanup, delayed iput queueing/running/waiting, and cachep init/destroy.

## Dependencies

The header includes Linux hash/refcount/spinlock/mutex/rwsem/fs/mm/compiler/fscrypt/lockdep headers, Btrfs UAPI tree definitions, Btrfs trace events, and local `ctree.h`, `block-rsv.h`, `extent_map.h`, and `extent-io-tree.h`.

It forward-declares VFS, Btrfs, bio, file extent, delayed node, ACL, iterator, and writeback types used by function prototypes. It depends on block reserve definitions because each inode embeds `struct btrfs_block_rsv`.

## Integration Points

- VFS integration is through the embedded `struct inode vfs_inode`, `BTRFS_I()` conversion, inode locking helpers, and dentry operations.
- Extent mapping and I/O integrate through `extent_map_tree`, `extent_io_tree`, ordered extents, checksum helpers, writeback, encoded I/O, and NOCOW checks.
- Space reservation integrates through the embedded inode block reserve and outstanding extent counters.
- Tree logging/fsync integrates through inode log fields, `log_mutex`, and full-sync/no-xattr/COW-error runtime flags.
- Directory/subvolume code uses directory index helpers, link/unlink APIs, root-stub state, and subvolume inode creation/deletion APIs.
- Orphan and delayed iput paths integrate inode lifecycle with transaction cleanup and asynchronous iput processing.
- Free-space cache uses `BTRFS_INODE_FREE_SPACE_INODE` to suppress normal outstanding-extent tracing and identify special inodes.

## Risks

- Many union fields are mode-dependent. Treating regular-file counters as directory counters, or relocation state as defrag bytes, would corrupt accounting.
- Several fields are protected by `inode->lock`, `log_mutex`, VFS inode lock, or mmap lock. The comments are precise; violating them risks fsync races, bad delayed allocation accounting, or incorrect disk size.
- `BTRFS_INODE_NEEDS_FULL_SYNC` must be set only in contexts described by the comment, because it races with ordered extent completion and reflink logging state.
- On 32-bit systems, inode identity must use `objectid` through `btrfs_ino()` rather than assuming `vfs_inode.i_ino` is wide enough.
- Compression decisions must respect NODATACOW/NODATASUM; bypassing `btrfs_inode_can_compress()` could create incompatible extent semantics.
- `BTRFS_INODE_NO_DELALLOC_FLUSH` exists to avoid deadlocks while reserving metadata with dirty locked ranges. Misuse can either deadlock or under-flush ENOSPC recovery.

## Test/Build Signals

- Build coverage should include 32-bit and 64-bit configurations because `btrfs_ino()` and `objectid` storage differ.
- Tests should cover fsync after buffered/direct/mmap writes, reflink/dedupe interactions, xattr changes, and COW write errors because the log-state flags interact subtly.
- Delalloc accounting tests should exercise set/clear/merge/split extent callbacks, outstanding extent counters, and stat block usage through `delalloc_bytes`.
- Directory tests should validate index allocation from `BTRFS_DIR_START_INDEX`, unlink logging state, and root-stub lookup behavior.
- Lockdep/KCSAN signals around `inode->lock`, `log_mutex`, VFS inode lock, or direct union-field access are meaningful regressions.
- Free-space-inode paths should verify that special inodes do not emit normal outstanding extent trace behavior and that their embedded block reserve usage remains balanced.

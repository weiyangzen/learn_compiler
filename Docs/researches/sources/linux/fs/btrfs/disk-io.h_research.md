# Research: sources/linux/fs/btrfs/disk-io.h

## Purpose
`disk-io.h` declares the public Btrfs disk I/O, mount lifecycle, root lookup, metadata buffer, superblock, log-tree, object-id, and cleanup APIs implemented mostly by `disk-io.c`. It is a central interface header for code that needs to read/write Btrfs metadata or access filesystem roots.

## Important APIs/Data Structures
- Superblock constants: `BTRFS_SUPER_MIRROR_MAX`, `BTRFS_SUPER_MIRROR_SHIFT`, `BTRFS_BDEV_BLOCKSIZE`, and inline `btrfs_sb_offset()`.
- Mount/lifecycle: `open_ctree()`, `close_ctree()`, `btrfs_start_pre_rw_mount()`, `btrfs_init_fs_info()`, `btrfs_free_fs_info()`, and `btrfs_check_leaked_roots()`.
- Metadata read/validation: `read_tree_block()`, `btrfs_find_create_tree_block()`, `btrfs_validate_extent_buffer()`, `btrfs_buffer_uptodate()`, `btrfs_read_extent_buffer()`, and `btree_csum_one_bio()`.
- Root management: `btrfs_read_tree_root()`, `btrfs_insert_fs_root()`, `btrfs_get_fs_root()`, `btrfs_get_new_fs_root()`, `btrfs_get_fs_root_commit_root()`, `btrfs_global_root_insert()`, `btrfs_global_root_delete()`, `btrfs_global_root()`, `btrfs_csum_root()`, `btrfs_extent_root()`, `btrfs_grab_root()`, `btrfs_put_root()`, `btrfs_free_fs_roots()`, and `btrfs_drop_and_free_fs_root()`.
- Commit/log/object helpers: `write_all_supers()`, `btrfs_commit_super()`, `btrfs_mark_buffer_dirty()`, log-tree initialization/addition functions, transaction cleanup functions, barrier tolerance, and object-id allocation functions.

## Control Flow
The header itself only exposes declarations. Its inline logic is limited to `btrfs_sb_offset()`, which maps a superblock mirror index to the corresponding on-disk offset, and `btrfs_grab_root()`, which safely increments a root refcount only if it is nonzero.

## Dependencies
- Includes `ctree.h`, `bio.h`, and `ordered-data.h` plus Linux size/compiler definitions.
- Forward declarations minimize compile coupling for block devices, superblocks, devices, roots, transactions, tree-parent checks, and extent buffers.

## Integration Points
- Used by mount, transaction, tree-log, root-tree, export/NFS, backref, qgroup, and metadata I/O code.
- The `btrfs_grab_root()` inline is part of root cache concurrency: callers can safely use roots looked up under locks after the refcount succeeds.
- Superblock offset constants coordinate read/write locations across superblock validation and commit paths.

## Risks
- Changing exported prototypes has broad blast radius because this header is central to Btrfs metadata and lifecycle code.
- `btrfs_sb_offset()` encodes fixed on-disk format semantics and is explicitly marked "do not change" for block size behavior.
- `btrfs_grab_root()` only protects object lifetime, not whether the tree has been dropped; callers must still check root state and references where required.

## Test/Build Signals
- Compile failures here expose API drift with `disk-io.c` or users of root/metadata lifecycle functions.
- Functional signals include successful mount/unmount, tree-block reads, log-tree operations, super commits, root lookup/release balance, and object-id allocation.

# Research: sources/linux/fs/f2fs/inode.c

## Purpose

`inode.c` implements F2FS inode lifecycle and on-disk inode synchronization: dirty marking, VFS flag projection, inode checksum verification and setting, inode sanity checks, on-disk inode read, `iget` setup, inode page update/writeback, eviction, failed-new-inode cleanup, inline/compression/project metadata transfer, and special metadata inode handling.

## Important APIs and Data Structures

- Public lifecycle APIs include `f2fs_mark_inode_dirty_sync`, `f2fs_set_inode_flags`, `f2fs_inode_chksum_verify`, `f2fs_inode_chksum_set`, `f2fs_iget`, `f2fs_iget_retry`, `f2fs_update_inode`, `f2fs_update_inode_page`, `f2fs_write_inode`, `f2fs_evict_inode`, and `f2fs_handle_failed_inode`.
- `struct f2fs_inode_info` caches F2FS-specific inode state such as flags, parent inode number, inline state, xattr nid, project id, compression settings, extent trees, GC failures, atomic/COW linkage, and dirty flags.
- `struct f2fs_inode` is the on-disk inode stored inside an inode node folio. This file maps between VFS inode fields and raw little-endian fields.
- Metadata inode numbers `F2FS_NODE_INO`, `F2FS_META_INO`, and `F2FS_COMPRESS_INO` are treated specially and receive metadata/compression address-space operations.
- Extra-attribute fields include project quota id, inode creation time, flexible inline xattr size, compression fields, and inode checksum.

## Control Flow

- Dirty marking in `f2fs_mark_inode_dirty_sync` skips new inodes, readonly filesystems, already-dirtied inodes, and uncommitted atomic files before calling `mark_inode_dirty_sync`.
- `f2fs_set_inode_flags` maps F2FS flags and encryption/verity/casefold state to VFS inode flags such as sync, append, immutable, noatime, dirsync, encrypted, verity, and casefold.
- Inode checksum verification first checks feature and layout eligibility, skips dirty/writeback folios outside check-fs builds, computes checksum over inode number, generation, and the raw inode with the checksum field zeroed, then warns on mismatch.
- `do_read_inode` validates nid range, reads the inode folio, copies raw fields into VFS/F2FS inode state, derives inline xattr size compatibility behavior, runs `sanity_check_inode`, recovers inline data-exist status if needed, repairs cold-node state for non-directories, reads special-device rdev, loads project id, creation time, compression settings, initializes extent trees, updates statistics, and releases the folio.
- `sanity_check_inode` rejects zero block counts, footer ino/nid mismatches, xattr nid equal to inode nid, single-link directories, bad extra-attribute sizing, unsupported compression metadata, invalid flexible inline xattr size, incompatible feature flags, invalid inline data/dentry combinations, casefold without feature support, bad xattr nid ranges, and invalid device-alias state.
- `f2fs_iget` allocates or reuses an inode. New inodes are read unless they are metadata inodes, flags are projected, and inode operations/file operations/address-space operations are selected according to inode type. Bad reads call `iget_failed`.
- `f2fs_update_inode` waits for inode-node writeback, dirties the node folio, writes VFS and F2FS cached fields back to the raw inode, stores extent and inline metadata, writes extra attributes, encodes rdev, clears inline marker for deleted inodes, refreshes disk-time cache, and sets checksum in check-fs builds.
- `f2fs_write_inode` skips metadata inodes and time-consistent clean inodes, errors on checkpoint failure, redirties when checkpoints are not ready, updates the inode page, and may balance the filesystem.
- `f2fs_evict_inode` aborts atomic writes, tears down COW inode links, truncates page cache, invalidates compression cache when needed, removes dirty/donate state, destroys extent trees, handles deletion through quota initialization, orphan/update list removal, freeze protection, block truncation, inode-page removal, retry on ENOMEM, statistics decrement, dirty-state assertions, node mapping invalidation, append/update inode requeue, free-nid failure handling, fscrypt cleanup, and final `clear_inode`.
- `f2fs_handle_failed_inode` handles partially created inodes by clearing nlink, writing and syncing inode state, unlocking the new inode, adding it to the orphan list if its node exists, or marking the nid free on failure.

## Dependencies

- Internal F2FS headers: `f2fs.h`, `node.h`, `segment.h`, and `xattr.h`.
- External compression headers: LZ4 and ZSTD are used to validate compression levels when configured.
- Other F2FS modules provide node folio lookup/removal, extent trees, inline helpers, compression address-space operations, dirty inode tracking, orphan tracking, quota state, checkpoint flags, fscrypt cleanup, and tracepoints.
- Kernel VFS inode cache, folios, writeback control, quota, ACL/file operation tables, special inode helpers, and memory allocation retry primitives are used throughout.

## Integration Points

- `f2fs_iget` installs operation tables from `file.c`, directory code, symlink code, special inode code, node/meta/compress address-space modules, and encryption symlink handlers.
- `file.c`, `inline.c`, `gc.c`, checkpoint code, and recovery code call inode update/writeback/eviction helpers to keep raw inode nodes synchronized.
- Compression state loaded here controls read/write paths, truncation alignment, stat attributes, GC behavior, and compression block accounting elsewhere.
- Inline sanity and recovery integrate with `inline.c` to prevent invalid mixed inline/block layouts.
- Project quota and uid/gid changes depend on inode update under operation locks to keep quota and raw inode state atomic.
- Dirty inode lists and append/update/flush inode entries interact with checkpoint and roll-forward recovery.

## Risks

- On-disk inode validation is a corruption boundary; accepting invalid extra-attribute, inline, compression, or xattr metadata can cascade into block or memory corruption.
- `f2fs_update_inode` must preserve atomic-file size semantics: uncommitted atomic files do not always write `i_size`.
- Eviction has many failure paths where dirty inode flags, quota repair flags, orphan entries, and FSCK-needed state must be set correctly.
- Metadata inodes are intentionally inaccessible through normal `iget` reuse; allowing them as regular inodes would expose internal mappings.
- Compression feature checks are configuration-sensitive; unsupported algorithms or levels must fail even if raw fields are present.
- Device-alias files require both feature support and pinned-file state; otherwise block invalidation and extent teardown can be unsafe.

## Test and Build Signals

- Build coverage should include compression variants, inode checksum, extra attributes, project quota, flexible inline xattr, casefold, fscrypt, fsverity, POSIX ACL, and check-fs configurations.
- Inode read tests should cover regular files, directories, symlinks, special files, metadata inodes, inline data/dentry, project quota, creation time, compression metadata, and extent cache initialization.
- Corruption tests should inject bad block counts, footer mismatches, invalid xattr nids, malformed extra attribute sizes, unsupported compression levels, invalid inline/block combinations, and inaccessible metadata inode lookups.
- Eviction tests should cover linked and unlinked inodes, dirty data cleanup, truncate failure injection, quota initialization failure, orphan handling, COW/atomic cleanup, compression cache invalidation, and free-nid failure recovery.
- Tracepoints around `iget`, writeback, and eviction plus dirty inode list state and FSCK-needed flags are important runtime signals.

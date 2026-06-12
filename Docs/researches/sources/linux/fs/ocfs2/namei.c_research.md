# Research: sources/linux/fs/ocfs2/namei.c

## Purpose
`namei.c` implements OCFS2 namespace mutation and lookup operations for the Linux VFS: lookup, create, mknod, mkdir, link, unlink/rmdir, rename, symlink, and orphan-directory transitions. It exports `ocfs2_dir_iops` as the directory inode operation table and also provides helper entry points used outside normal VFS create/unlink paths to create files directly in the orphan directory and later move them into a real directory.

## Important APIs/Data Structures
- `ocfs2_dir_iops` wires VFS operations to OCFS2 implementations: `.create`, `.lookup`, `.link`, `.unlink`, `.rmdir`, `.symlink`, `.mkdir`, `.mknod`, `.rename`, plus attribute, ACL, xattr, and fiemap hooks from other OCFS2 files.
- `ocfs2_mknod()`, `ocfs2_mkdir()`, `ocfs2_create()`, and `ocfs2_symlink()` allocate and initialize new inodes, reserve metadata/data/quota resources, journal changes, add directory entries, and instantiate dentries.
- `ocfs2_link()`, `ocfs2_unlink()`, and `ocfs2_rename()` update directory entries and link counts under cluster locks and journal handles.
- `ocfs2_orphan_add()`, `ocfs2_orphan_del()`, `ocfs2_create_inode_in_orphan()`, `ocfs2_add_inode_to_orphan()`, `ocfs2_del_inode_from_orphan()`, and `ocfs2_mv_orphaned_inode_to_new()` manage normal orphaned inodes and append-DIO orphan entries.
- `struct ocfs2_dir_lookup_result` is the directory lookup/insert context passed between directory search/preparation and update helpers.
- `struct ocfs2_dinode` is the on-disk inode image updated for link counts, flags, timestamps, orphan slots, and symlink payloads.
- `OCFS2_ORPHAN_NAMELEN` names normal orphan entries as fixed 16-character hex block numbers; `OCFS2_DIO_ORPHAN_PREFIX` adds `dio-` for append direct-I/O orphan entries.

## Control Flow
Lookup locks the parent directory in PR mode, resolves the name to a block number, calls `ocfs2_iget()`, clears stale maybe-orphan state, splices the inode into the dcache, and attaches an OCFS2 dentry lock before dropping the parent cluster lock. Negative dentries receive generation tracking instead.

Creation starts with quota initialization and an exclusive parent inode lock. It checks link limits and duplicate names, prepares a directory insertion slot, reserves inode/metadata/data allocation contexts, initializes ACL/security xattr requirements, starts a transaction, blocks signals, allocates quota, claims an inode, initializes the dinode in `__ocfs2_mknod_locked()`, optionally fills a new directory, initializes ACL/security xattrs, attaches the dentry lock, adds the directory entry, hashes the inode, and instantiates the dentry. Rollback clears link counts, frees quota, releases allocation contexts, removes dentry lock state, and marks failed new inodes to skip orphan handling.

Link takes a deterministic double parent-directory lock, verifies the source name still maps to the old inode block, locks the target inode, increments link counts and ctime in the dinode, adds the new directory entry, attaches the new dentry lock, and instantiates the new dentry.

Unlink locks the parent and child, verifies the directory entry still points at the dentry inode, checks directory emptiness when needed, forces remote dentry invalidation, prepares an orphan entry when the inode will become unlinkable, deletes the parent entry, drops link counts, updates parent times/link counts, and adds the inode to the orphan directory when final removal/recovery requires it.

Rename handles cluster-wide directory cycles with a rename lock for cross-directory directory moves, double-locks parents, locks the old child and possible target child, validates source and target consistency, prepares either an overwrite or insertion, performs the add/update in the target directory, updates old inode ctime, deletes the old source entry, adjusts `..` and parent link counts for directory moves, marks affected inodes dirty, and moves dentry lock state.

Symlink follows the create path but chooses fast symlink storage inside `ocfs2_dinode.id2.i_symlink` when the target fits; otherwise it allocates one cluster and writes symlink data blocks through `ocfs2_create_symlink_data()`.

## Dependencies
This file depends heavily on OCFS2 subsystems included at the top: allocation (`alloc.h`, `suballoc.h`), directory manipulation (`dir.h`), distributed locking (`dlmglue.h`, `dcache.h`), extent mapping, journaling, inode population, system files, symlink ops, xattrs, ACLs, quota helpers, and block-buffer I/O. Kernel dependencies include VFS inode/dentry APIs, quotaops, slab allocation, highmem, and inode versioning.

## Integration Points
- VFS enters through `ocfs2_dir_iops`.
- Dentry coherency integrates with `ocfs2_dentry_attach_lock()`, `ocfs2_dentry_move()`, and remote dentry lock invalidation.
- Journaling integrates through `ocfs2_start_trans()`, `ocfs2_journal_access_*()`, `ocfs2_journal_dirty()`, and `ocfs2_commit_trans()`.
- Allocation integrates through inode, metadata, cluster, and directory insertion reservation helpers.
- Orphan handling integrates with slot-local `ORPHAN_DIR_SYSTEM_INODE` system files.
- Tracepoints from `ocfs2_trace.h` cover most paths for runtime debugging.

## Risks
- Correctness depends on lock ordering in `ocfs2_double_lock()` and rename lock use; mistakes can deadlock cluster nodes or permit directory cycles.
- Many paths modify both VFS inode state and on-disk dinodes; rollback gaps can leave link counts, orphan flags, or dentry lock state inconsistent.
- Orphan entry naming is block-number based, so any mismatch between claimed inode location and orphan preparation would break recovery.
- Rename first adds/updates the target then deletes the old entry; the code has explicit filesystem-error reporting if the old delete fails after target insertion.
- Direct-I/O orphan handling uses separate flags/slot fields, increasing recovery-state combinations.

## Test/Build Signals
- Build signals: this file must compile with the matching Linux VFS inode operation prototypes, OCFS2 journal credit helpers, tracepoint definitions, and on-disk structures from `ocfs2_fs.h`.
- Runtime test signals include successful create/mkdir/mknod/symlink/link/unlink/rmdir/rename operations on clustered and local mounts, cross-directory directory rename rejection for cycles, hard-link limit enforcement, fast and non-fast symlink reads, quota failure rollback, and orphan recovery after interrupted unlink/append-DIO flows.
- Tracepoints such as `ocfs2_lookup`, `ocfs2_mknod`, `ocfs2_rename`, `ocfs2_orphan_add_*`, and `ocfs2_orphan_del` provide observability for these paths.

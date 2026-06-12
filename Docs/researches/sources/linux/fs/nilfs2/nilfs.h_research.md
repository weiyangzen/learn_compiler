# Research: sources/linux/fs/nilfs2/nilfs.h

## Purpose

`nilfs.h` is the central local NILFS header. It defines the in-memory inode extension, dynamic inode state flags, transaction context, mount-level helpers/macros, logging wrappers, and declarations for the NILFS operations used across the listed files.

The file is the main contract that lets namespace code, page/buffer code, segment construction, sufile management, and superblock management share inode, transaction, and operation-table types.

## Important APIs/Data Structures

- `struct nilfs_inode_info` embeds a VFS inode and stores NILFS-specific flags, bmap state, xattr pointer, directory lookup cursor, checkpoint number, associated inode, dirty list node, inode buffer, and current root.
- `NILFS_I()` converts a VFS inode to `struct nilfs_inode_info`.
- `NILFS_BMAP_I()` converts a bmap back to its owning inode info.
- Dynamic inode flags include `NILFS_I_NEW`, `NILFS_I_DIRTY`, `NILFS_I_QUEUED`, `NILFS_I_BUSY`, `NILFS_I_COLLECTED`, `NILFS_I_UPDATED`, `NILFS_I_INODE_SYNC`, and `NILFS_I_BMAP`.
- Inode type flags include normal, GC, btree-node-cache, and shadow-cache inodes.
- Superblock commit flags: `NILFS_SB_COMMIT` and `NILFS_SB_COMMIT_ALL`.
- Inode-number macros classify metadata, system, valid, and private inodes.
- `struct nilfs_transaction_info` tracks nested transactions through `current->journal_info`.
- Transaction flags include dynamic allocation, synchronous construction, GC context, commit, and writer context.
- Inline helpers query transaction state, apply inherited inode flags, and initialize ACL mode behavior when POSIX ACL support is disabled.
- Function declarations cover directory helpers, inode helpers, superblock helpers, GC cache helpers, sysfs helpers, exported operation tables, and the filesystem type.

## Control Flow

Most listed implementation files include this header before using NILFS inode state or transaction APIs. VFS mutations begin a `nilfs_transaction_info`, set dirty state through inode helpers, and eventually commit or abort. Segment-construction code reads the transaction flags to decide whether it is in GC, writer, or synchronous construction context.

The header also centralizes inode classification. Code that handles metadata or system inodes uses the macros here to decide whether an inode number is valid, private, or part of the root metadata set.

## Dependencies

This header includes Linux kernel, buffer, spinlock, block-device, filesystem, and NILFS on-disk API headers, plus the listed local `the_nilfs.h` and `bmap.h` through the source tree. Within the listed files, it is consumed by `mdt.h`, `namei.c`, `page.c`, `recovery.c`, `segment.c`, `sufile.c`, and `super.c`.

## Integration Points

- `namei.c` depends on transaction, inode, directory, logging, and operation-table declarations.
- `segment.c` owns the implementation of transaction functions declared here and consumes inode flags/state heavily.
- `super.c` implements inode allocation, logging, superblock commit helpers, checkpoint attachment, and the filesystem type declared here.
- `sufile.c` uses `nilfs_error()`, `nilfs_warn()`, metadata inode declarations, and superblock state.
- `page.c` uses `NILFS_I()` state and address-space operation declarations.

## Risks

- `current->journal_info` is shared infrastructure. NILFS transaction code must preserve foreign filesystem data and restore it exactly.
- Dynamic inode state bits drive segment-constructor handoff. Wrong bit transitions can lose dirty data, double-submit buffers, or leak inode references.
- Inode classification macros use bit masks for low inode numbers; adding or changing special inode numbers requires updating these masks consistently.
- `nilfs_init_acl()` masks mode by `current_umask()` when POSIX ACL support is disabled, so new inode mode behavior is partly hidden behind an inline helper.
- Logging macros compile to different behavior depending on `CONFIG_PRINTK`; `nilfs_error()` still sets filesystem error state in the non-printk path.

## Test/Build Signals

- Build success validates that all operation-table declarations and prototypes match their implementation signatures.
- Transaction tests should show nested begin/commit/abort restoring `journal_info`, respecting sync/GC/writer flags, and never deadlocking with segment construction.
- Inode lifecycle tests should show dirty, queued, busy, collected, and updated flags moving through writeback as expected.
- Mount and namespace workloads exercise the header-level contracts by combining VFS operations, segment construction, and superblock updates.

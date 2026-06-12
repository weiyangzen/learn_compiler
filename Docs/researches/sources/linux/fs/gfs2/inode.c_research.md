# Research: sources/linux/fs/gfs2/inode.c

## Purpose

`inode.c` implements GFS2 inode lookup, creation, deletion, directory operations, rename/exchange, permission checks, getattr/setattr, symlink resolution, fiemap, seek-data/seek-hole, and inode operation tables. It is the main bridge between VFS inode operations and GFS2's clustered glock, quota, resource-group, directory, and transaction machinery.

## Important APIs/Data Structures

- Inode setup and lookup:
  - `gfs2_set_iop()` installs inode/file operation tables based on `i_mode` and localflock settings.
  - `gfs2_setup_inode()` forces inode mapping allocations to use no-filesystem-reclaim context.
  - `gfs2_inode_lookup()` creates or finds VFS inodes, acquires inode and iopen glocks, verifies generation/block type, sets `GLF_INSTANTIATE_NEEDED`, attaches glock objects, and unlocks new inodes.
  - `gfs2_lookup_by_inum()`, `gfs2_lookup_meta()`, and `gfs2_lookupi()` provide number-based and directory-name-based lookup.
- Creation and allocation:
  - `create_ok()`, `munge_mode_uid_gid()`, `alloc_dinode()`, `gfs2_init_dir()`, `gfs2_init_xattr()`, `init_dinode()`, `gfs2_trans_da_blks()`, `link_dinode()`, and `gfs2_create_inode()`.
  - VFS wrappers: `gfs2_create()`, `gfs2_symlink()`, `gfs2_mkdir()`, `gfs2_mknod()`, and `gfs2_atomic_open()`.
- Link/unlink/rename:
  - `gfs2_link()`, `gfs2_unlink_ok()`, `gfs2_unlink_inode()`, `gfs2_unlink()`.
  - `gfs2_ok_to_move()`, `update_moved_ino()`, `gfs2_rename()`, `gfs2_exchange()`, and `gfs2_rename2()`.
- Deallocation:
  - `gfs2_dinode_dealloc()` frees dinode blocks and clears related pages.
  - `gfs2_final_release_pages()` releases inode and glock metadata pages during incomplete creation or deallocation.
- Metadata and access:
  - `gfs2_get_link()` reads stuffed symlink contents.
  - `gfs2_permission()` wraps generic permission checks in shared glock acquisition when needed.
  - `gfs2_setattr()`, `gfs2_setattr_simple()`, and `setattr_chown()` update attributes and quota ownership.
  - `gfs2_getattr()` fills stat data and maps immutable/append flags.
  - `gfs2_fiemap()` runs iomap fiemap under a shared glock with user-fault retry.
  - `gfs2_seek_data()` and `gfs2_seek_hole()` call iomap seek helpers under shared glock protection.
  - `gfs2_update_time()` upgrades an existing holder to exclusive when timestamps must be updated.
- Operation tables:
  - `gfs2_file_iops`
  - `gfs2_dir_iops`
  - `gfs2_symlink_iops`

## Control Flow

Lookup flow:

1. `gfs2_inode_lookup()` calls `iget5_locked()` by disk address.
2. For new inodes, it creates inode and iopen glocks, takes the iopen glock shared, optionally locks the inode glock with `GL_SKIP`, verifies generation and block type, marks instantiate-needed, attaches the inode object, and either instantiates from disk or seeds mode/generation from the directory entry.
3. It installs operation tables and unlocks the new inode.

Create flow:

1. The parent directory quota data is acquired, resource index is updated, and the parent directory glock is taken exclusive.
2. The name and permissions are checked; existing entries may satisfy atomic open.
3. A new VFS inode is allocated and initialized, ACL/security needs are calculated, disk flags are inherited, and a dinode block is allocated with quota/resource reservations.
4. Inode and iopen glocks are created and acquired; the dinode and optional xattr block are initialized in a transaction.
5. ACLs/security xattrs are applied, the directory entry is linked, the inode is marked dirty, and the dentry is instantiated.
6. Failure paths unwind glocks, quota references, directory-add reservations, ACLs, xattrs, and the allocated dinode.

Rename flow:

1. Cross-directory renames take the global rename glock and validate directory movement to avoid cycles.
2. Parent/source/target inode glocks are initialized with `GL_ASYNC` and acquired with timeout/retry through `gfs2_glock_async_wait()`.
3. Existing target inodes may require resource-group locking for unlink state changes.
4. The code validates source and destination entries, permissions, link counts, and directory emptiness.
5. A transaction updates dotdot when needed, unlinks the target if present, removes the old entry, and adds the new one.

Attribute flow takes the inode glock exclusive, validates with VFS helpers, routes size changes to truncation logic, ownership changes through quota transfer, and simple mode/time changes through transaction-wrapped setattr.

## Dependencies

Within the listed subset:

- `gfs2.h` supplies constants.
- `incore.h` supplies inode, glock, holder, superblock, allocation, and quota structures.
- `glock.h` supplies lock states, flags, holder APIs, iopen delete helpers, and object attachment.
- `inode.h` declares public functions and inline predicates/block helpers implemented or used here.
- `glops.h` supplies `gfs2_inode_glops` and `gfs2_iopen_glops`.

The file also depends on Linux VFS/namei/ACL/security/iomap APIs and other GFS2 directory, bmap, xattr, quota, rgrp, transaction, meta I/O, and superblock helpers declared outside this subset.

## Integration Points

- `file.c` file operation tables are selected by `gfs2_set_iop()`, and `gfs2_open_common()` is called during lookup/atomic-open completion.
- `glock.c` supplies glock lookup/acquisition, async waits, delete verification, and object pointer management.
- `glops.c` later instantiates and refreshes inode glocks marked by `gfs2_inode_lookup()`.
- `incore.h` defines `struct gfs2_inode` fields filled from disk and updated by directory/attribute operations.
- `inode.h` exposes key functions to other GFS2 files in the subset.

## Risks

- Creation has a long failure path after disk blocks are allocated but before the inode is fully linked. The code explicitly notes a crash window where allocated blocks can look like valid inodes.
- Lock ordering is critical for link, unlink, rename, and exchange. Async multi-glock acquisition mitigates deadlocks but introduces retry and cleanup complexity.
- Generation/block-type verification prevents stale inode reuse; bypassing or misusing `GFS2_BLKST_FREE` semantics can return stale or deleted inodes.
- `gfs2_permission()` must handle RCU/nonblocking permission checks by returning `-ECHILD` instead of blocking.
- Rename/exchange must correctly update dotdot, link counts, and directory entries in one transaction; partial logic changes can corrupt directory topology.
- Attribute changes interact with quota ownership, truncation, ACL chmod, and transaction nesting.

## Test/Build Signals

- Build success verifies inode operation signatures and exported prototypes.
- Functional signals include lookup, create, atomic open, mkdir, symlink, mknod, link, unlink, rmdir, rename, exchange, getattr, setattr, chmod/chown, ACL/security xattrs, fiemap, seek-data/hole, and symlink read.
- Cluster tests should stress concurrent lookup/create/unlink/rename from multiple nodes, including stale-generation and iopen delete verification.
- Error-path tests should check quota failures, allocation failures, existing-target rename, directory cycle rejection, and cleanup without leaked glocks or quota references.

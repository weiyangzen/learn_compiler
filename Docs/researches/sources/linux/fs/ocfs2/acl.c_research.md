# Research: sources/linux/fs/ocfs2/acl.c

## Purpose
`acl.c` implements OCFS2 POSIX ACL conversion, retrieval, setting, chmod updates, and new-inode ACL initialization. It stores ACLs in OCFS2 xattrs and coordinates inode locks, xattr semaphores, and journaled inode mode updates.

## Important APIs/Data Structures
- `ocfs2_acl_from_xattr()` converts little-endian on-disk ACL entries into `struct posix_acl`.
- `ocfs2_acl_to_xattr()` converts `struct posix_acl` back to OCFS2 little-endian xattr format.
- `ocfs2_get_acl_nolock()` fetches access/default ACL xattrs without taking the main inode lock itself.
- `ocfs2_acl_set_mode()` updates in-memory and on-disk inode mode/ctime, starting a transaction when one is not supplied.
- `ocfs2_set_acl()` writes or removes access/default ACL xattrs and updates the ACL cache.
- `ocfs2_iop_set_acl()` and `ocfs2_iop_get_acl()` are inode-operation entry points.
- `ocfs2_acl_chmod()` rewrites the access ACL after chmod.
- `ocfs2_init_acl()` initializes ACLs for newly created inodes from the parent default ACL or current umask.

## Control Flow
ACL get maps the requested ACL type to an OCFS2 xattr index, queries the xattr size, allocates a buffer, reads the value, converts it, and returns NULL for missing ACLs. ACL set rejects symlinks, maps ACL type to xattr index, serializes ACL data if present, and writes through either an existing journal handle or the generic xattr setter. The inode-operation set path takes an inode lock, updates mode for access ACLs through POSIX ACL helpers, journals the mode update, then writes the ACL xattr. New-inode initialization fetches the parent default ACL, applies umask if none exists, optionally writes a default ACL for directories, creates an access ACL, and journals resulting mode changes.

## Dependencies
The file depends on kernel POSIX ACL, slab, string, module/init, and fs_struct APIs. It uses OCFS2 internals from `ocfs2.h`, `alloc.h`, `dlmglue.h`, `file.h`, `inode.h`, `journal.h`, `ocfs2_fs.h`, `xattr.h`, and `acl.h`, plus mask logging through `cluster/masklog.h`.

## Integration Points
- `acl.h` exports the public ACL functions to the rest of OCFS2.
- `Makefile` links `acl.o` into the core OCFS2 object.
- Xattr storage is handled by `ocfs2_xattr_get_nolock()`, `ocfs2_xattr_set()`, and `ocfs2_xattr_set_handle()`.
- Inode locking is coordinated through `ocfs2_inode_lock_tracker()` and `ocfs2_inode_unlock_tracker()`.
- Journal updates use `ocfs2_start_trans()`, `ocfs2_journal_access_di()`, `ocfs2_update_inode_fsync_trans()`, `ocfs2_journal_dirty()`, and `ocfs2_commit_trans()`.

## Risks
- The xattr conversion functions use `sizeof(struct posix_acl_entry)` for stored entry sizing while casting to `struct ocfs2_acl_entry`; this relies on compatible layout expectations.
- `ocfs2_iop_set_acl()` uses `nop_mnt_idmap` rather than its `idmap` argument when updating mode, which is an integration detail worth reviewing for idmapped mounts.
- Locking order between inode locks, `ip_xattr_sem`, and journal transactions must remain consistent.
- Partial failure during mode update followed by ACL xattr update can leave mode changed without the intended ACL unless error paths are correct.
- RCU ACL lookup is unsupported and returns `-ECHILD`.

## Test/Build Signals
- ACL tests should cover access/default ACL get/set/remove, symlink rejection, non-directory default ACL rejection, chmod propagation, ACL cache updates, and missing ACL behavior.
- New-inode tests should cover parent default ACL inheritance and umask fallback.
- Clustered tests should exercise lock tracking and journaled mode updates under contention.
- Build coverage should include OCFS2 as module and built-in with POSIX ACL support selected.

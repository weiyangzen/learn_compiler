# Research: sources/linux/fs/ocfs2/xattr.h

## Purpose
This header declares OCFS2's extended attribute public interface for the rest of the filesystem. It exposes xattr namespace identifiers, VFS xattr handlers, security-xattr bootstrap state, normal get/set/list/remove entry points, creation-time reservation helpers, refcount attachment, reflink copying, and security/ACL initialization.

## Important APIs and Data Structures
- `enum ocfs2_xattr_type` maps OCFS2 xattr namespace indexes for user, POSIX ACL access/default, trusted, and security attributes.
- `struct ocfs2_security_xattr_info` carries LSM-provided security xattr state during inode creation: whether a security xattr is enabled, name, value pointer, and value length.
- `ocfs2_xattr_user_handler`, `ocfs2_xattr_trusted_handler`, `ocfs2_xattr_security_handler`, and `ocfs2_xattr_handlers` connect OCFS2 to VFS xattr dispatch.
- `ocfs2_listxattr()`, `ocfs2_xattr_get_nolock()`, `ocfs2_xattr_set()`, and `ocfs2_xattr_set_handle()` are the core query and mutation API.
- `ocfs2_xattr_value_buf` binds an external xattr value root to its containing buffer head and journal access callback. It is the shared bridge for inline, block, and bucket-backed value trees.
- `ocfs2_xattr_attach_refcount_tree()` and `ocfs2_reflink_xattrs()` expose the refcount/reflink integration surface.

## Control Flow
- Callers needing normal VFS xattr operations use the xattr handlers, which route into `xattr.c`.
- Creation paths first call calculation helpers such as `ocfs2_calc_security_init()` or `ocfs2_calc_xattr_init()` to estimate clusters, metadata, and credits, then call `ocfs2_xattr_set_handle()` inside the already-open transaction.
- File clone/reflink paths use `ocfs2_reflink_xattrs()` and can follow with `ocfs2_init_security_and_acl()` if security should be regenerated.
- Inode delete/truncate cleanup paths call `ocfs2_xattr_remove()` with the dinode buffer.

## Dependencies
- Requires Linux xattr definitions from `<linux/xattr.h>` and init annotations from `<linux/init.h>`.
- Uses OCFS2 types defined elsewhere, including `handle_t`, `struct ocfs2_dinode`, `struct ocfs2_alloc_context`, `struct ocfs2_caching_info`, and `struct ocfs2_cached_dealloc_ctxt`.
- Depends on buffer-head based OCFS2 metadata access because most APIs accept `struct buffer_head *`.

## Integration Points
- Included by OCFS2 inode, file creation, reflink, ACL, and cleanup code that needs to coordinate xattrs with transactions.
- `ocfs2_xattr_value_buf` is intentionally shared with code that manipulates xattr value extent trees, so journal callbacks can match the storage container.
- Namespace indexes must match the on-disk encoding used by `xattr.c` and the VFS handler map.

## Risks
- This header exposes no implementation checks; callers must obey locking and transaction preconditions documented in `xattr.c`.
- `ocfs2_xattr_get_nolock()` explicitly assumes the caller already holds required inode/xattr locking.
- Creation-time helpers and `ocfs2_xattr_set_handle()` must agree on allocation and journal-credit accounting. A mismatch can fail inode creation after partial work.
- `struct ocfs2_security_xattr_info.value` ownership is subtle because `xattr.c` may allocate a copied LSM value for later transactional installation.

## Test and Build Signals
- Compile coverage should catch mismatched prototypes across OCFS2 creation, ACL, reflink, and inode cleanup units.
- Runtime validation should cover normal VFS xattr handlers, creation-time security/ACL initialization, xattr removal on inode deletion, and reflink with and without preserved security metadata.

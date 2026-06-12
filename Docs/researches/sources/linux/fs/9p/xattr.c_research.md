# Research: sources/linux/fs/9p/xattr.c

## Purpose
Implements 9P extended attribute get/set/list operations and VFS xattr handlers.

## Important APIs/data structures
Key APIs are `v9fs_fid_xattr_get`, `v9fs_xattr_get`, `v9fs_fid_xattr_set`, `v9fs_xattr_set`, `v9fs_listxattr`, and `v9fs_xattr_handlers`. Handlers cover `user.*`, `trusted.*`, and optional `security.*` prefixes.

## Control flow
Get opens an xattr fid with `p9_client_xattrwalk`, either returns required size or reads the attribute into the caller buffer, then drops the attr fid. Set clones the target fid, creates/replaces/removes the xattr with `p9_client_xattrcreate`, writes the value through the xattr fid, and clunks it. List uses xattrwalk with an empty name. VFS handlers prepend the namespace prefix before delegating.

## Dependencies
Depends on p9 xattr protocol client calls, fid lookup/clone, VFS xattr handler APIs, and POSIX ACL xattr names indirectly through ACL code.

## Integration points
`vfs_super.c` installs `v9fs_xattr_handlers` for dotl mounts unless xattrs are disabled. `acl.c` reuses fid-level xattr get/set for POSIX ACL storage.

## Risks
Size handling must distinguish query, ERANGE, and EOVERFLOW cases. Set writes must propagate either create or write errors, and cloned xattrs fids must always be put. Security handler exposure depends on `CONFIG_9P_FS_SECURITY`.

## Test/build signals
Runtime signals include getfattr/setfattr/listxattr behavior, ACL xattr access, security label handling when enabled, and correct buffer-size probing.

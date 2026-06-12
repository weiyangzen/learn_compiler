# Research: sources/linux/fs/nfs/nfs3acl.c

## Purpose
`nfs3acl.c` implements POSIX ACL get/set/list behavior for NFSv3 using the auxiliary NFSACL RPC program. It converts VFS ACL requests into GETACL/SETACL RPCs, manages inode ACL cache state, and exposes ACL xattr names.

## Important APIs/Data Structures
- `nfs3_get_acl()` retrieves access/default ACLs and caches results race-safely.
- `nfs3_proc_setacls()` applies access/default ACLs after create-style operations, treating unsupported ACLs as success for compatibility.
- `nfs3_set_acl()` is the VFS inode `set_acl` hook.
- `nfs3_listxattr()` lists POSIX ACL xattr names when ACLs exist.
- `nfs3_prepare_get_acl()`, `nfs3_complete_get_acl()`, and `nfs3_abort_get_acl()` use POSIX ACL sentinels to coordinate concurrent cache fills.

## Control Flow
Get ACL revalidates inode change state, builds an ACL mask based on requested type and directory status, installs sentinel cache entries, calls `ACLPROC3_GETACL`, frees any XDR-allocated pages, refreshes inode attributes, validates returned mask, normalizes equivalent access ACLs to `NULL`, and updates or forgets cached ACLs. Set ACL builds a SETACL request, validates entry counts and buffer/page requirements, calls `ACLPROC3_SETACL`, zaps access and ACL caches, refreshes inode attributes, and disables ACL capability for unsupported protocol errors.

## Dependencies
The file depends on POSIX ACL APIs, NFSACL constants and XDR structures, NFS capability checks, RPC calls through `server->client_acl`, inode revalidation/refresh helpers, and `nfs3_fs.h`.

## Integration Points
`nfs3proc.c` attaches `nfs3_get_acl`, `nfs3_set_acl`, and `nfs3_listxattr` to NFSv3 inode operations when ACL support is enabled, and calls `nfs3_proc_setacls()` after create/mkdir/mknod. `nfs3client.c` creates the ACL RPC client and sets `NFS_CAP_ACLS`.

## Risks
ACL page allocation and freeing must match XDR behavior. Unsupported ACL errors mutate `server->caps`, affecting future operations. The cache sentinel protocol must be preserved to avoid racing VFS ACL cache users. `nfs3_proc_setacls()` hides `-EOPNOTSUPP`, which is intentional but can mask ACL application failure.

## Test/Build Signals
Runtime signals include `getfacl`/`setfacl` against NFSv3 mounts, directories with default ACLs, servers without NFSACL support, ACL xattr listing, concurrent ACL reads, and create paths with inherited default ACLs. Build requires `CONFIG_NFS_V3_ACL`.

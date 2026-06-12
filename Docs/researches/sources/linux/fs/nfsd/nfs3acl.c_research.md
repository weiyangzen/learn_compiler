# Research: sources/linux/fs/nfsd/nfs3acl.c

## Purpose
`nfs3acl.c` implements the NFSACL version 3 auxiliary RPC program for GETACL and SETACL.

## Important APIs/Data Structures
- Procedure handlers are `nfsd3_proc_getacl()`, `nfsd3_proc_setacl()`, and NULL.
- Decode helpers parse NFSv3 filehandles, masks, and POSIX ACL payloads.
- Encode helpers emit NFSv3 status, post-op attributes, ACL masks/lists, and SETACL post-op attributes.
- `nfsd_acl_procedures3` and `nfsd_acl_version3` register the version 3 ACL procedure table.

## Control Flow
GETACL verifies the filehandle with no-op access, validates the mask, fetches access/default ACLs, and synthesizes an access ACL from mode when the inode has none. SETACL verifies setattr permission, obtains write access, locks the inode, applies access and default ACLs, drops locks/write access, releases decoded ACLs, and reports an NFS status.

The XDR layer decodes request arguments into shared `nfsd3_*` structs. GETACL replies include post-op attributes both on success and failure; SETACL replies use status plus post-op attributes.

## Dependencies
- POSIX ACL and inode ACL APIs.
- NFSD VFS, cache, and NFSv3 XDR helpers.
- Linux NFSACL definitions.

## Integration Points
- Registered as `nfsd_acl_version3` with `nfsd_dispatch`.
- Shares structures and helper routines with core NFSv3 XDR code.
- Mutates filesystem ACLs via VFS ACL interfaces under NFSD permission checks.

## Risks
- Failure paths must avoid leaking ACL references allocated during decode or lookup.
- SETACL reports `nfserrno(error)` after ACL operations; error initialization and flow must remain correct.
- Default ACL behavior for non-directories is inherited from POSIX ACL/VFS handling and legacy compatibility assumptions.

## Test/Build Signals
- Compile with NFSv3 ACL support and POSIX ACLs.
- Runtime tests should cover successful and failing GETACL/SETACL, invalid masks, no-access-ACL fallback, post-op attributes after failures, and permission-denied cases.

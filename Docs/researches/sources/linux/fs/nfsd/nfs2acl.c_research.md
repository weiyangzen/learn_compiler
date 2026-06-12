# Research: sources/linux/fs/nfsd/nfs2acl.c

## Purpose
`nfs2acl.c` implements the NFSACL version 2 auxiliary RPC program for GETACL, SETACL, GETATTR, and ACCESS operations.

## Important APIs/Data Structures
- Procedure handlers include `nfsacld_proc_getacl()`, `nfsacld_proc_setacl()`, `nfsacld_proc_getattr()`, `nfsacld_proc_access()`, and NULL.
- Decode helpers parse filehandles, ACL masks, ACL payloads, and access masks.
- Encode helpers emit v2-style status, attributes, ACL masks/lists, and access results.
- Release helpers drop filehandle and POSIX ACL references.
- `nfsd_acl_procedures2` and `nfsd_acl_version2` register the RPC procedure table.

## Control Flow
GETACL verifies the filehandle, validates the requested mask, fetches attributes, obtains access/default POSIX ACLs, and synthesizes a minimal ACL from mode bits when no access ACL exists. SETACL verifies setattr permissions, obtains write access, locks the inode, sets access and default POSIX ACLs, then returns updated attributes. GETATTR and ACCESS are small wrappers around NFSD filehandle verification, attribute lookup, and access checks.

XDR decode functions populate shared NFSv3 ACL argument structs, and encode functions return status followed by attributes and requested ACL data. Release callbacks clean up ACL references allocated during decode or lookup.

## Dependencies
- POSIX ACL APIs: `get_inode_acl()`, `posix_acl_from_mode()`, `set_posix_acl()`, and release helpers.
- NFSD filehandle, VFS, cache, and XDR helpers from `nfsd.h`, `cache.h`, `xdr3.h`, and `vfs.h`.
- Linux NFSACL definitions from `<linux/nfsacl.h>`.

## Integration Points
- Uses NFSv3-style XDR structures and helpers for the NFSACL v2 side protocol.
- Registered as `nfsd_acl_version2` with `nfsd_dispatch`.
- Underlying permission and attribute operations are shared with core NFSD VFS code.

## Risks
- ACL mask validation differs slightly from NFSv3 ACL status handling; invalid masks return server-side NFS errors.
- SETACL must release decoded ACLs on all exits.
- Inode locking and `fh_want_write()`/`fh_drop_write()` must remain balanced around ACL mutations.
- Comments note legacy Solaris behavior for missing ACLs and default ACLs on non-directories.

## Test/Build Signals
- Build requires NFSACL and POSIX ACL support.
- Runtime tests should cover GETACL masks, missing ACL synthesis from mode, SETACL for access and default ACLs, permission denial, and ACCESS result encoding.

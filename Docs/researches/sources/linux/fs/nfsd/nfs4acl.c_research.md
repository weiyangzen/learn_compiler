# Research: sources/linux/fs/nfsd/nfs4acl.c

## Purpose
`nfs4acl.c` converts between Linux POSIX ACLs and NFSv4 ACL representations and encodes NFSv4 special principals.

## Important APIs/Data Structures
- `nfsd4_get_nfs4_acl()` reads POSIX access/default ACLs and builds an `struct nfs4_acl`.
- `nfsd4_acl_to_attr()` converts a received NFSv4 ACL into POSIX ACL attributes in `struct nfsd_attrs`.
- `nfs4_acl_bytes()` computes allocation size for an NFSv4 ACL with a given ACE count.
- `nfs4_acl_get_whotype()` maps `OWNER@`, `GROUP@`, `EVERYONE@`, or named principals to internal who types.
- `nfs4_acl_write_who()` writes special who strings into an XDR stream.
- Internal conversion state uses `struct posix_acl_summary`, `struct posix_acl_state`, `struct posix_ace_state`, and named user/group state arrays.

## Control Flow
POSIX-to-NFSv4 conversion fetches access ACLs, synthesizes from mode when needed, optionally fetches directory default ACLs, allocates a worst-case NFSv4 ACL, summarizes effective POSIX permissions, and emits ordered ALLOW/DENY ACEs for owner, named users, group owner, named groups, and everyone. Default ACLs become inheritable ACEs.

NFSv4-to-POSIX conversion initializes effective and default permission state, validates ACE types and supported flags, processes non-inheritable ACEs into the effective state, processes inheritable ACEs into the default state for directories, copies missing owner/group/other entries from effective to default when needed, materializes POSIX ACLs, sorts named entries, and returns them through `nfsd_attrs`.

Special-principal helpers map well-known strings to internal whotypes and write those strings during ACL XDR encoding.

## Dependencies
- POSIX ACL allocation, validation expectations, sorting requirements, and release APIs.
- NFSD ACL structures from `acl.h`, request/filehandle types from `nfsd.h`/`nfsfh.h`, and VFS attribute plumbing.
- NFSv4 ACE constants and XDR stream helpers.

## Integration Points
- NFSv4 GETATTR/SETATTR ACL handling uses these conversion functions.
- `nfsd_attrs` carries resulting POSIX ACLs into VFS setattr paths.
- XDR ACL encoding uses `nfs4_acl_get_whotype()` and `nfs4_acl_write_who()` for principal fields.

## Risks
- POSIX and NFSv4 ACL models are not equivalent; conversion deliberately errs restrictive when mapping NFSv4 ACLs to POSIX.
- Unsupported ACE flags or non-ALLOW/DENY ACE types result in `nfserr_attrnotsupp`.
- Directory inheritance semantics are approximated by POSIX default ACLs, including copying missing base entries.
- ACL allocation sizes assume worst-case deny/allow expansion; count bugs would corrupt ACE arrays.
- Sorting named users/groups is required before POSIX ACL validation.

## Test/Build Signals
- Build with `CONFIG_NFSD_V4` and POSIX ACL support.
- Runtime tests should cover mode-only files, access ACLs, directory default ACLs, named users/groups, DENY ACEs, unsupported flags, special whotypes, and SETATTR ACL round-trips.

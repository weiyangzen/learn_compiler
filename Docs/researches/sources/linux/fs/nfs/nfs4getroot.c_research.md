# Research: sources/linux/fs/nfs/nfs4getroot.c

## Purpose

This small file obtains and validates the NFSv4 pseudo-filesystem root filehandle during server setup. It ensures the root filehandle returned by the server names a directory and copies the server FSID into the `nfs_server`.

## Important APIs and Data Structures

- `nfs4_get_rootfh(struct nfs_server *server, struct nfs_fh *mntfh, bool auth_probe)` is the only exported function in this file.
- It allocates `struct nfs_fattr`, calls `nfs4_proc_get_rootfh()`, checks `NFS_ATTR_FATTR_TYPE`, validates `S_ISDIR(fattr->mode)`, and copies `fattr->fsid` into `server->fsid`.
- Inputs are the target server, output mount filehandle, and an `auth_probe` flag controlling security probing in the lower procedure call.

## Control Flow

The function allocates an fattr object and initializes the return value to `-ENOMEM`. It calls the NFSv4 procedure layer to fetch the root filehandle and attributes. If the procedure fails, the error is returned. If the reply lacks a valid type or reports a non-directory, it returns `-ENOTDIR`. On success it copies the FSID and frees the fattr before returning.

## Dependencies

The file depends on `nfs_alloc_fattr()`, `nfs_free_fattr()`, `nfs4_proc_get_rootfh()`, NFS attribute validity flags, file type macros, and `struct nfs_server`/`struct nfs_fh` definitions from NFS client headers.

## Integration Points

- `nfs4client.c` calls `nfs4_get_rootfh()` from `nfs4_server_common_setup()` before server probing and insertion into global lists.
- The lower `nfs4_proc_get_rootfh()` implementation lives in the NFSv4 procedure layer and may use security probing depending on the mount context.
- The FSID copied here becomes part of the server identity used by later mount and inode operations.

## Risks

The function is simple, but returning success for a non-directory root would corrupt mount semantics. Missing or stale FSID data would affect server identity and inode association. Error reporting is intentionally direct; callers must free the broader server allocation on failure.

## Test/Build Signals

Build coverage requires NFSv4 client support. Runtime signals include successful NFSv4 mount setup and correct failure on a malformed or non-directory pseudo-root response. Debug output uses `NFSDBG_CLIENT` when `nfs4_proc_get_rootfh()` fails.

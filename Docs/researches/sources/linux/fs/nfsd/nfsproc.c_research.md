# Research: sources/linux/fs/nfsd/nfsproc.c

## Purpose
`nfsproc.c` implements the NFSv2 RPC procedure handlers and the `svc_version` table for NFS protocol version 2. It adapts decoded NFSv2 arguments into NFSD VFS/filehandle helpers and maps richer internal/NFSv3+/v4 errors back to NFSv2 status values.

## Important APIs/Data Structures
- `nfsd_map_status` converts unsupported or newer status values to NFSv2-compatible errors.
- Procedure handlers cover `NULL`, `GETATTR`, `SETATTR`, `LOOKUP`, `READLINK`, `READ`, `WRITE`, `CREATE`, `REMOVE`, `RENAME`, `LINK`, `SYMLINK`, `MKDIR`, `RMDIR`, `READDIR`, and `STATFS`.
- `nfsd_init_dirlist_pages` prepares a page-backed XDR buffer for NFSv2 READDIR.
- `nfsd_procedures2[]` binds each procedure number to handler, decoder, encoder, release function, argument/result size, cache policy, XDR result size, and name.
- `nfsd_version2` exports the NFSv2 service version with dispatch through `nfsd_dispatch`.

## Control Flow
SUNRPC dispatch decodes arguments with functions from `nfsxdr.c`, calls the selected `nfsd_proc_*` handler, then encodes results. Most handlers copy or initialize filehandles, call VFS-facing helpers from `vfs.h`, collect attributes with `fh_getattr` on success, release consumed handles with `fh_put`, map status through `nfsd_map_status`, and return `rpc_success`.

Read and write paths clamp or reserve response payload space before invoking `nfsd_read`/`nfsd_write`; jukebox responses mark `RQ_DROPME`. Create is the most complex path: it verifies and write-locks the parent directory, starts VFS creation, composes a child filehandle, handles NFSv2 overloaded create semantics for special files and existing regular files, then either creates a locked object or truncates an existing one.

READDIR initializes an XDR page buffer, calls `nfsd_readdir` with `nfssvc_encode_entry`, patches the final cookie, and later encodes EOF state in the response encoder.

## Dependencies
- XDR declarations and structs from `xdr.h` and implementation in `nfsxdr.c`.
- VFS helpers from `vfs.h`: lookup, read, write, create, unlink, rename, link, symlink, readdir, statfs, setattr, and permission checks.
- Filehandle helpers from `nfsfh.h` through included headers.
- Tracepoints for selected VFS operations.
- Reply cache policies consumed by `nfsd_dispatch`.

## Integration Points
- `nfssvc.c` includes `nfsd_version2` in the program version table when `CONFIG_NFSD_V2` is enabled.
- `nfsxdr.c` owns the decoders, encoders, and release callbacks referenced by `nfsd_procedures2[]`.
- Duplicate reply caching uses `RC_REPLBUFF` or `RC_REPLSTAT` for non-idempotent operations.

## Risks
- NFSv2 create semantics are intentionally overloaded and compatibility-driven; changes can break legacy clients or special-file behavior.
- Every handler must release all verified filehandles exactly once; release callbacks handle some response handles but argument handles are often released directly.
- NFSv2 lacks modern status granularity, so `nfsd_map_status` can hide precise errors and must remain protocol-compatible.
- READDIR buffer sizing and cookie patching must avoid overrun while preserving resumable directory offsets.

## Test/Build Signals
- Requires `CONFIG_NFSD_V2` for inclusion in service tables.
- NFSv2 client tests should cover every procedure, duplicate request replay for non-idempotent calls, old `touch`/setattr behavior, special-file create cases, and READDIR continuation.
- Interop testing with legacy clients is valuable because many branches preserve historical Sun/Solaris/IRIX expectations.

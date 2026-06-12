# Research: sources/linux/fs/nfsd/nfs3proc.c

## Purpose
`nfs3proc.c` implements NFSv3 server procedure handlers and registers the NFSv3 RPC procedure table.

## Important APIs/Data Structures
- Procedure handlers cover NULL, GETATTR, SETATTR, LOOKUP, ACCESS, READLINK, READ, WRITE, CREATE, MKDIR, SYMLINK, MKNOD, REMOVE, RMDIR, RENAME, LINK, READDIR, READDIRPLUS, FSSTAT, FSINFO, PATHCONF, and COMMIT.
- `nfsd3_map_status()` maps internal NFSD statuses to NFSv3-compatible status codes.
- `nfsd3_create_file()` implements unchecked, guarded, and exclusive regular-file create semantics.
- `nfsd3_init_dirlist_pages()` prepares page-backed XDR buffers for READDIR replies.
- `nfsd_procedures3` maps procedure numbers to handlers, decode/encode/release functions, reply cache policy, argument/result sizes, and names.
- `nfsd_version3` exports the NFSv3 service version.

## Control Flow
Each handler copies or initializes response filehandles, calls shared NFSD VFS helpers, maps errors through `nfsd3_map_status()`, and returns `rpc_success` so the RPC layer encodes the NFS status in the reply body. Non-idempotent operations use duplicate reply cache replay buffers in the procedure table.

Read and write handlers clamp offsets and counts to server payload and `OFFSET_MAX`, reserve reply payload space for reads, and pass page or xdr buffers to VFS helpers. Create handles exclusive verifiers by mapping verifier words to atime/mtime, applying legacy high-bit clearing, and comparing existing zero-length files for idempotency. READDIR/READDIRPLUS prepare page-backed directory list buffers and use callbacks from `nfs3xdr.c` to encode entries.

## Dependencies
- NFSD shared VFS operations from `vfs.h` and filecache operations for COMMIT.
- NFSv3 XDR decode/encode functions from `xdr3.h`/`nfs3xdr.c`.
- Duplicate reply cache constants from `cache.h` and tracepoints from `trace.h`.
- Filesystem constants for FSINFO/PATHCONF special cases.

## Integration Points
- Registered through `nfsd_version3` and dispatched by the SunRPC/NFSD service layer.
- Uses filecache for COMMIT via `nfsd_file_acquire_gc()`.
- READDIR/READDIRPLUS callbacks integrate with `nfsd_readdir()` and `nfs3svc_encode_entry3()`/`entryplus3()`.

## Risks
- Procedure table entries must match argument/result structs, XDR functions, release functions, cache policy, and protocol numbers.
- Count and offset clamping prevents overflow and oversized replies; mistakes can corrupt XDR buffers or violate protocol limits.
- Exclusive create relies on verifier-derived timestamps and filesystem timestamp behavior.
- READDIRPLUS must suppress filehandle generation across mountpoints and honor `NFSEXP_NOREADDIRPLUS`.

## Test/Build Signals
- Build NFSv3 server support and verify all procedure table symbols link.
- Runtime coverage should include all NFSv3 operations, duplicate reply replay for mutating operations, large read/write limits, exclusive create replay, READDIR cookies, READDIRPLUS disabled exports, and COMMIT verifier behavior.

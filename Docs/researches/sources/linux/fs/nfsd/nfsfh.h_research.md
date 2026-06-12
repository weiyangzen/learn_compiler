# Research: sources/linux/fs/nfsd/nfsfh.h

## Purpose
`nfsfh.h` defines the wire and internal layout of NFSD filehandles and declares the filehandle helper API implemented in `nfsfh.c`. It is the shared contract for encoding, verifying, comparing, hashing, updating, and releasing NFS filehandles.

## Important APIs/Data Structures
- `struct knfsd_fh` stores raw filehandle bytes and current size, up to `NFS4_FHSIZE`.
- `struct svc_fh` wraps `knfsd_fh` with resolved `dentry`, `svc_export`, max size, WCC flags, write mount state, cookie width, and pre/post operation attributes.
- `enum nfsd_fsid` identifies fsid encodings such as device, numeric fsid, encoded device, UUID variants, and UUID-plus-inode.
- `mk_fsid` emits fsid words for a chosen encoding; `key_len` gives fsid key size.
- Inline helpers include `fh_init`, `fh_copy`, `fh_copy_shallow`, `fh_match`, `fh_fsid_match`, `fh_want_write`, `fh_drop_write`, `knfsd_fh_hash`, and `fh_clear_pre_post_attrs`.
- Public declarations include `fh_verify`, `fh_verify_local`, `fh_compose`, `fh_update`, `fh_getattr`, WCC attribute fillers, `fh_put`, and `nfsd4_change_attribute`.

## Control Flow
Callers initialize a `svc_fh` with `fh_init`, decode or compose raw handle data, verify it with `fh_verify`, perform VFS work, optionally collect pre/post attributes, and release resources with `fh_put`. Mutating operations use `fh_want_write` before updates and `fh_drop_write` or `fh_put` afterwards.

The header also fixes the byte-level handle layout: version/auth/fsid/fileid descriptor bytes followed by variable fsid and fileid data. `mk_fsid` and `key_len` are used by both composition and lookup to keep fsid construction and parsing consistent.

## Dependencies
- Core kernel helpers for CRC32, SUNRPC service request state, i_version/statx semantics, exportfs file IDs, and NFSv4 handle sizing.
- NFSD export declarations from `export.h`.

## Integration Points
- `nfsxdr.c` decodes NFSv2 handles into `svc_fh` and encodes raw handle bytes in responses.
- `nfsproc.c` owns many `svc_fh` lifetimes around NFSv2 operations.
- `nfsfh.c` implements the declared APIs and consumes the layout macros.
- VFS mutating paths rely on `fh_want_write` to protect against remounts during writes.

## Risks
- The handle layout intentionally mixes host-endian opaque fields and network-endian-derived values; callers must preserve the established conventions.
- `fh_copy` warns if the source has a live dentry because shallow-copying references would corrupt lifetime management.
- `mk_fsid` assumes the caller supplies valid UUID memory for UUID encodings.
- Forgetting `fh_put` leaks dentry/export references or mount write protection.

## Test/Build Signals
- Static and sparse builds should watch endian casts, pointer aliasing to `u32`, and object lifetime warnings.
- Runtime coverage should include filehandle round-trips across all fsid encodings supported by export configuration.
- Mutation tests should validate mount write acquisition/release around create, setattr, write, rename, and unlink paths.

# Research: sources/linux/fs/nfsd/nfsfh.c

## Purpose
`nfsfh.c` implements NFSD filehandle lookup, verification, composition, write-access tracking, weak cache consistency attribute capture, and NFSv4 change attribute generation. It bridges opaque on-the-wire filehandles to exports and dentries while enforcing export security and access policy.

## Important APIs/Data Structures
- Public APIs: `fh_verify`, `fh_verify_local`, `fh_compose`, `fh_update`, `fh_getattr`, `fh_fill_pre_attrs`, `fh_fill_post_attrs`, `fh_fill_both_attrs`, `fh_put`, `fsid_source`, and `nfsd4_change_attribute`.
- `nfsd_set_fh_dentry` decodes a `struct knfsd_fh`, finds the export, verifies an optional signed filehandle MAC, and calls `exportfs_decode_fh_raw`.
- `fh_append_mac` and `fh_verify_mac` use the per-net `fh_key` with SipHash for `NFSEXP_SIGN_FH` exports.
- `nfsd_acceptable` validates subtree exports by walking parent dentries and checking execute permissions.
- `set_version_and_fsid_type` chooses filehandle fsid encoding using a reference filehandle, export `fsid`, export UUID, or device encoding.

## Control Flow
Filehandle verification enters `fh_verify`, which calls `__fh_verify` with request credentials and auth domains. If the handle has not already been resolved, `nfsd_set_fh_dentry` validates the handle header, decodes fsid data, looks up the matching export, optionally overrides credentials for no-subtree-check decode, verifies signed handles, and resolves the fileid to a dentry. After lookup, `__fh_verify` checks pseudoroot restrictions, sets export credentials, validates object type, checks transport security and RPC auth flavor, marks the transport valid, and finally calls `nfsd_permission`.

Filehandle composition runs `fh_compose`: it picks a version/fsid type, stores export and dentry references, emits the fsid with `mk_fsid`, and calls `_fh_update` to encode the object-specific fileid unless the object is the export root. `_fh_update` uses `exportfs_encode_fh` and appends a MAC when the export requires signed handles. `fh_update` completes handles for newly created dentries before replies go on the wire.

Attribute helpers use `fh_getattr` with protocol-specific `STATX` masks, then snapshot pre/post attributes for NFSv3 weak cache consistency and NFSv4 change values. `fh_put` releases dentry/export references, drops mount write access, and clears cached attributes.

## Dependencies
- Export lookup and export option checks from NFSD export/cache code.
- VFS/exportfs primitives: `exportfs_decode_fh_raw`, `exportfs_encode_fh`, `vfs_getattr`, dentries, mounts, and inode permission checks.
- NFSD auth/security helpers: `nfsd_setuser`, `check_xprtsec_policy`, `check_security_flavor`, and `nfsd_permission`.
- Per-net stats from `stats.h` for stale filehandle counts, and tracepoints from `trace.h`.

## Integration Points
- NFS procedure handlers call `fh_verify`, `fh_compose`, `fh_update`, `fh_getattr`, and `fh_put` around VFS operations.
- XDR encoding uses `fsid_source` to select the NFSv2 `fsid` representation.
- `nfsctl.c` can set `nn->fh_key`; this file consumes it for signed filehandles.
- NFSv4 code uses `nfsd4_change_attribute` for changeid generation.

## Risks
- Filehandle parsing is security-critical; incorrect length, fsid type, or MAC handling can allow stale, cross-export, or forged handles.
- Credential overrides for `NFSEXP_NOSUBTREECHECK` must be balanced and constrained to decode operations.
- Export option changes can affect repeated `fh_verify` calls on the same `svc_fh`, so permission checks intentionally rerun even after dentry lookup.
- Change attribute generation assumes time does not go backwards when combining ctime and change cookies for regular files without monotonic change cookies.

## Test/Build Signals
- Exercise exports with device fsids, user fsids, UUID fsids, subtree checking, v4 pseudoroots, and signed filehandles.
- Negative tests should cover malformed handles, stale handles, bad MACs, insecure source ports, wrong auth flavors, wrong object types, and mount write failures.
- Build requires exportfs, SUNRPC auth, crypto SipHash, and optional NFSv4 paths for change attributes.

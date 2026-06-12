# Research: sources/linux/fs/nfsd/vfs.h

## Purpose
`vfs.h` declares the nfsd VFS helper interface implemented mainly by `vfs.c`. It provides common permission flags, the attribute bundle used by NFSv4 ACL/label-aware setattr and create flows, the readdir callback type, and prototypes for nfsd lookup, I/O, metadata, namespace mutation, xattr, and permission helpers.

## Important APIs/Data Structures
- `NFSD_MAY_*` flags describe nfsd-specific access modes and hints: basic read/write/exec, setattr/truncate, lockd, owner override, local device access, GSS bypass modes, lease behavior, read-if-exec, 64-bit cookies, and localio tracing.
- `nfsd_filldir_t` is the callback signature used by `nfsd_readdir`.
- `struct nfsd_attrs` groups an input `struct iattr`, optional security label, optional access/default POSIX ACLs, and output error slots for label and ACL application.
- Inline helpers `nfsd_attrs_free` and `nfsd_attrs_valid` manage ACL references and detect whether any attribute payload exists.
- Prototypes cover `nfserrno`, lookup/mount traversal, setattr, create, access, commit, open/read/write, symlink/link/rename/unlink, readdir, statfs, permission, synchronous file close, and NFSv4-gated fallocate, clone, and xattr APIs.

## Control Flow
Callers decode protocol arguments into file handles, names, attributes, and payloads, then call this interface. Functions generally return `__be32` NFS statuses rather than Linux errnos, except lower-level open/lease helpers that return host errnos. `struct nfsd_attrs` lets create and setattr paths carry multiple metadata updates through a single server-side operation and then report individual label/ACL failures to protocol encoders.

## Dependencies
The header includes `<linux/fs.h>`, `<linux/posix_acl.h>`, `nfsfh.h`, and `nfsd.h`. It forward-declares `struct nfsd_file` and uses kernel types such as `struct svc_rqst`, `struct svc_fh`, `struct svc_export`, `struct xdr_buf`, `struct kstatfs`, `struct readdir_cd`, `struct iattr`, `struct xdr_netobj`, and `struct file`.

## Integration Points
- Procedure handlers and XDR code use these prototypes to bridge decoded protocol operations to VFS behavior.
- `filecache.h` users coordinate with `nfsd_open_verified`, `nfsd_iter_read`, `nfsd_vfs_write`, `nfsd_commit`, and `nfsd_filp_close`.
- NFSv4 compound code uses the conditional APIs for xattrs, clone, and fallocate.
- Trace formatting in `trace.h` depends on the `NFSD_MAY_*` flag set.

## Risks
- `NFSD_MAY_*` bit values intentionally overlap Linux `MAY_*` bits for read/write/exec; changing them would break `nfsd_permission`.
- `nfsd_attrs_free` releases ACLs but does not clear pointers, so callers must avoid double release.
- Some prototypes return host errnos while nearby APIs return NFS status codes; mixing them up would create incorrect wire responses.
- `CONFIG_NFSD_V4` guards must match implementation availability to avoid unresolved symbols or dead code.

## Test/Build Signals
- Header validity is checked by any nfsd build that compiles procedure, file-cache, and VFS code.
- Configuration coverage should include `CONFIG_NFSD_V4` on and off and POSIX ACL support on and off.
- Runtime validation comes indirectly through operations declared here: lookup, setattr/create with ACLs, read/write/commit, readdir, xattr, clone, and fallocate.

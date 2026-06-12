# Research: sources/linux/fs/smb/client/export.c

## Purpose
`export.c` contains the CIFS client's limited NFS export support. It defines export operations used when CIFS mounts are re-exported through NFSD, but only when `CONFIG_CIFS_NFSD_EXPORT` is enabled.

## Important APIs and Data Structures
- `cifs_get_parent()` is the file's only local helper. It logs the request and currently returns `ERR_PTR(-EACCES)`.
- `cifs_export_ops` is a `const struct export_operations` with `.encode_fh = generic_encode_ino32_fh` and `.get_parent = cifs_get_parent`.
- The file relies on VFS `struct dentry` and exportfs `struct export_operations`.

## Control Flow
With `CONFIG_CIFS_NFSD_EXPORT` enabled, CIFS exposes `cifs_export_ops`. Exportfs can encode file handles through the generic 32-bit inode helper. Parent lookup requests call `cifs_get_parent()`, which does not yet implement remote parent reconstruction and denies access.

When the config option is disabled, this file contributes no export operations.

## Dependencies
The file includes Linux VFS and exportfs headers plus CIFS globals, debug logging, and CIFS filesystem declarations. It also depends conceptually on stable server inode numbers, as noted in the file comment: exported CIFS mounts should use `serverino` and an explicit `fsid` in NFS exports.

## Integration Points
`cifs_export_ops` is consumed by the CIFS superblock setup code outside this file when NFSD export support is enabled. The generic file-handle encoder integrates with exportfs, while missing `.fh_to_dentry` and the placeholder parent lookup limit practical NFSD re-export behavior.

## Risks
The implementation is intentionally incomplete. `generic_encode_ino32_fh` is limited for CIFS because server inode numbers can be 64-bit and generation numbers are not meaningful here. `cifs_get_parent()` always fails, and the comment notes mandatory export operations such as `.fh_to_dentry` are not implemented. Without `serverino`, file handles can be unstable across remounts or reconnects.

## Test and Build Signals
Build coverage depends on `CONFIG_CIFS_NFSD_EXPORT`. Runtime signals are mostly negative: attempts to export a CIFS mount through NFSD should show that file-handle encoding exists but parent reconstruction is denied. Any future expansion needs tests for `serverino`, explicit NFS `fsid`, reconnect stability, 64-bit inode handling, and file-handle decode behavior.

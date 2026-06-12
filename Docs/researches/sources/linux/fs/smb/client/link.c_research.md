# Research: sources/linux/fs/smb/client/link.c

## Purpose
This file implements CIFS hardlink and symlink operations, including Minshall+French symlink emulation, legacy Unix-extension symlinks, SFU symlink/special-file emulation, and native SMB2/SMB3 reparse symlinks.

## Important APIs and Data Structures
- Minshall+French constants define a fixed-size `XSym` file layout with length, MD5 checksum, and target string fields.
- `parse_mf_symlink()`, `format_mf_symlink()`, `couldbe_mf_symlink()`, `check_mf_symlink()`, and `create_mf_symlink()` implement the Minshall+French symlink format.
- Legacy SMB1 helpers `cifs_query_mf_symlink()` and `cifs_create_mf_symlink()` are compiled when insecure legacy support is enabled.
- SMB2/SMB3 helpers `smb3_query_mf_symlink()` and `smb3_create_mf_symlink()` perform equivalent open/read/write operations with SMB2 FIDs.
- VFS operations `cifs_hardlink()` and `cifs_symlink()` implement hardlink and symlink creation.

## Control Flow
Minshall+French symlink detection first checks whether metadata looks like a regular file with the exact emulation size. If so, `check_mf_symlink()` reads the file through the server's `query_mf_symlink` op, validates the header, target length, and MD5 checksum, then rewrites the fattr as an `S_IFLNK` with a symlink target. Creation reverses the process by formatting the fixed-size file and checking that the full payload was written.

`cifs_hardlink()` builds source and target paths, chooses Unix-extension hardlink creation when enabled, otherwise calls `server->ops->create_hardlink`, drops the target dentry to force server lookup, increments the source inode nlink on success when locally cached, and marks source metadata stale.

`cifs_symlink()` chooses behavior from `cifs_symlink_type()`: legacy Unix symlink, Minshall+French file, SFU node, or native/NFS/WSL reparse symlink. After successful non-reparse creation, it queries the new inode through POSIX, Unix, or normal metadata paths and instantiates the dentry.

## Dependencies
The file depends on Linux VFS inode/dentry interfaces, MD5 hashing, CIFS path building, NLS conversion, SMB1 and SMB2 protocol open/read/write/close routines, reparse helpers, and mount context flags such as `CIFS_MOUNT_MF_SYMLINKS` and `CIFS_MOUNT_UNX_EMUL`.

## Integration Points
`inode.c` calls `check_mf_symlink()` while building fattrs and installs symlink inode operations when fattrs become `S_IFLNK`. `readdir.c` may mark possible Minshall+French symlinks for later revalidation. Native reparse symlink creation integrates with reparse helpers and SMB2 create contexts. Hardlink behavior updates local inode link counts so cached attributes stay plausible until revalidation.

## Risks
- The Minshall+French format is fixed-size and checksum-based; short reads/writes or malformed payloads must be treated carefully to avoid false symlinks.
- MD5 is used as a format integrity check, not as a security boundary, but accepting malformed emulation files would misclassify regular files as symlinks.
- Symlink creation behavior depends on mount flags, server capabilities, and compile-time legacy support; unsupported combinations often return `-EOPNOTSUPP`.
- Native reparse symlink handling can differ between Windows, WSL, NFS, and SMB servers.
- Local nlink updates for hardlinks are optimistic and require later server revalidation for full correctness.

## Test and Build Signals
- Build should cover both SMB3-only and `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` configurations.
- Runtime tests should create and read Minshall+French symlinks, native SMB3 reparse symlinks, SFU symlinks, hardlinks, hardlink fallback failures, symlink target length limits, malformed Minshall+French payloads, and servers without hardlink/symlink ops.

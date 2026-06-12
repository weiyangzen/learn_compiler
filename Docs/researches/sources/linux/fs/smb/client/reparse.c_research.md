# Research: sources/linux/fs/smb/client/reparse.c

## Purpose
This file implements CIFS/SMB reparse-point handling for symlinks and special files. It can create native Windows symlinks, NFS-style reparse points, WSL/LX reparse points, and native AF_UNIX socket tags, then parse server-provided reparse buffers back into CIFS open-info and inode attribute state.

## Important APIs/Data Structures
- `create_reparse_symlink()` dispatches symlink creation by mount-selected symlink type: native, NFS, or WSL.
- `mknod_reparse()` creates special files through native socket tags or NFS/WSL reparse formats.
- `parse_reparse_point()` decodes `IO_REPARSE_TAG_NFS`, `IO_REPARSE_TAG_SYMLINK`, WSL symlinks, and zero-length WSL special-file tags.
- `cifs_reparse_point_to_fattr()` converts parsed reparse data into `struct cifs_fattr` mode, type, uid/gid, and device metadata.
- `smb2_parse_native_symlink()` handles native symlink target conversion, including NT path prefixes and share-root-relative symlinks.
- Key buffers include `struct reparse_data_buffer`, `struct reparse_symlink_data_buffer`, `struct reparse_nfs_data_buffer`, `struct reparse_wsl_symlink_data_buffer`, SMB2 EA create contexts, and `struct cifs_open_info_data`.

## Control Flow
Creation starts with a public dispatcher, builds a reparse data buffer and optional create EA context, then calls `tcon->ses->server->ops->create_reparse_inode()`. Native symlink creation converts Linux targets into SMB/UTF-16 form, detects whether relative targets are directories by opening the resolved target with `CREATE_NOT_FILE` or `CREATE_NOT_DIR`, and instantiates the returned inode. Parsing starts from a tag switch, validates buffer sizes and embedded strings, stores decoded symlink targets in `data`, and later maps tags to inode file types through `cifs_reparse_point_to_fattr()`.

## Dependencies
The implementation depends on CIFS mount context and path helpers from `cifsglob.h`, `fs_context.h`, `cifsproto.h`, and Unicode conversion helpers from `cifs_unicode.h`. It uses SMB2 create context and IOCTL structures via `smb2proto.h` and common reparse tag definitions through `reparse.h` and `../common/smbfsctl.h`.

## Integration Points
SMB version operations supply `create_reparse_inode()`, `open()`, and `close()` callbacks, so this file works for SMB2/3 and for SMB1 where reparse support is wired through `smb1ops.c`. Attribute conversion feeds the common inode materialization path through `struct cifs_open_info_data` and `struct cifs_fattr`. The symlink-root mount option influences native absolute symlink translation.

## Risks
The highest-risk areas are path translation and buffer validation. Native symlink conversion must avoid corrupting NT prefixes, reject unsupported absolute targets, and avoid embedded NULs. WSL EA parsing must ensure mode/type consistency and require `$LXDEV` for block/char devices. Directory-vs-file symlink detection can fall back to file symlinks when target probing is denied or inconclusive, which may affect Windows symlink resolution.

## Test/Build Signals
Build coverage depends on CIFS/SMB client compilation with reparse support. Runtime signals include successful symlink and mknod operations for native, NFS, and WSL reparse modes, plus correct inode mode and `rdev` results after lookup. Error traces use `smb_EIO*` trace IDs for malformed buffers, which are useful for targeted negative tests.

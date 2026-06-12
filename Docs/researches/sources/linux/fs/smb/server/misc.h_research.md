# Research: sources/linux/fs/smb/server/misc.h

## Purpose
Declares shared utility interfaces for ksmbd path/name handling, directory entry conversion, NT time conversion, and optional procfs reporting helpers.

## Important APIs/Data Structures
- Path/name APIs: `match_pattern`, `ksmbd_validate_filename`, `parse_stream_name`, `convert_to_nt_pathname`, `convert_to_unix_name`, and slash conversion helpers.
- Share APIs: `ksmbd_casefold_sharename` and `ksmbd_extract_sharename`.
- Directory response API: `ksmbd_convert_dir_info_name` and `KSMBD_DIR_INFO_ALIGNMENT`.
- Time APIs: `NTFS_TIME_OFFSET`, `ksmbd_NTtimeToUnix`, `ksmbd_UnixTimeToNT`, and `ksmbd_systime`.
- Procfs helpers under `CONFIG_PROC_FS`: `ksmbd_proc_init`, cleanup/reset/create helpers, and constant/flag rendering helpers.
- `struct ksmbd_const_name`: maps numeric constants to display names for proc output.

## Control Flow
This header only defines declarations and no-op inline procfs stubs for non-procfs builds. Runtime flow is supplied by `misc.c` and `proc.c`.

## Dependencies
- Conditional `linux/proc_fs.h` include for procfs builds.
- Forward declarations for share configs, NLS tables, stat structures, file records, directory info, and proc sequence types.
- Implementations depend on SMB constants and VFS data from neighboring server files.

## Integration Points
- Included by files needing path conversion, SMB time conversion, or procfs support.
- `proc.c` implements the proc functions declared here.
- VFS, SMB2 PDU handling, tree connect, and directory listing code use these helpers to keep protocol formatting consistent.

## Risks
- Header-level conditional stubs mean procfs callers compile out silently when `CONFIG_PROC_FS` is disabled.
- Memory ownership for returned strings is implicit in declarations; callers need implementation knowledge to free allocations.
- Time conversion constants are protocol-visible and must not drift from NTFS/SMB expectations.

## Test/Build Signals
- Builds with and without `CONFIG_PROC_FS` confirm conditional declarations and stubs.
- Link failures catch missing implementations for utility APIs.
- SMB integration tests for tree connect, directory enumeration, and file metadata validate callers of these declarations.

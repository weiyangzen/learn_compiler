# Research: sources/linux/fs/smb/client/smb2file.c

## Purpose
This file contains SMB2 file-level helpers for opening files, parsing symlink error responses, adjusting symlink target semantics for POSIX versus Windows path behavior, unlocking byte ranges, and replaying mandatory locks to the server.

## Important APIs and Data Structures
`smb2_open_file()` is the main open helper. It converts the path to UTF-16, conditionally adds `FILE_READ_ATTRIBUTES`, calls `SMB2_open()`, retries access-denied opens without `FILE_READ_ATTRIBUTES`, handles `STATUS_STOPPED_ON_SYMLINK`, requests network resiliency with `FSCTL_LMR_REQUEST_RESILIENCY`, fetches a server inode number when needed, and fills `struct cifs_open_info_data`.

`symlink_data()` parses `struct smb2_err_rsp` payloads, including both old-style `ErrorData` and SMB2 error contexts, to locate a `struct smb2_symlink_err_rsp`. `smb2_parse_symlink_response()` validates substitute and print-name ranges and calls `smb2_parse_native_symlink()`. `smb2_fix_symlink_target_type()` appends a trailing slash for directory symlinks on non-POSIX mounts and rejects file symlink targets that end in slash.

`smb2_unlock_range()` builds batches of `struct smb2_lock_element` unlock records from `struct cifsLockInfo` entries associated with a `struct cifsFileInfo`. `smb2_push_mandatory_locks()` and `smb2_push_mand_fdlocks()` walk cached mandatory lock lists and send batched `smb2_lockv()` calls.

## Control Flow
The open path allocates a UTF-16 path, adjusts desired access, sends `SMB2_open()`, and handles retry or symlink-specific failure data before returning. If the tree connection requests resilient handles, it sends an ioctl after a successful open and disables resiliency on `-EOPNOTSUPP`. When create response data is requested, the helper ensures `IndexNumber` is set either from the open response or a follow-up `SMB2_get_srv_num()`.

The symlink parser first finds a trusted symlink error structure, checks tags and bounds, extracts substitute-name metadata, and hands native-target conversion to the shared symlink parser. The target-type fixer then reconciles Linux path expectations with SMB server behavior.

The unlock path takes `cinode->lock_sem`, walks locks that are fully covered by the caller's unlock range and owned by the current process unless flock/OFD semantics apply, removes locally cacheable locks, or batches remote unlocks. If a remote batch fails, the moved locks are restored to the file lock list.

## Dependencies
The file depends on CIFS core structures (`cifs_open_parms`, `cifs_open_info_data`, `cifsFileInfo`, `cifsLockInfo`, `cifsInodeInfo`), SMB2 protocol calls (`SMB2_open`, `SMB2_ioctl`, `SMB2_get_srv_num`, `smb2_lockv`), UTF-16 path conversion from `smb2misc.c`, symlink parsing helpers, kernel file-lock types, and shared SMB2 status definitions.

## Integration Points
VFS open and inode lookup paths use `smb2_open_file()` to establish SMB2 handles and gather metadata. Symlink handling integrates with inode lookup through `cifs_open_info_data->symlink_target` and with reparse-point handling in `smb2inode.c`.

Byte-range lock code integrates with CIFS local lock tracking under `cinode->lock_sem`, server maximum-buffer limits, and the SMB2 lock vector operation. Resilient-handle setup integrates with tree-connection policy through `tcon->use_resilient` and `tcon->handle_timeout`.

## Risks
Symlink error parsing is security-sensitive because it walks server-provided error contexts and offsets. The code performs length, alignment, tag, and buffer-end checks, but future changes must preserve those bounds checks before dereferencing context data.

`smb2_open_file()` mutates `oparms->desired_access` and `oparms->create_options` around retries and symlink reopen logic; callers relying on those fields after failure need to account for the helper's cleanup paths. Lock batching depends on a racy but locally captured `server->maxBuf`; incorrect sizing would risk invalid lock vectors.

The unlock path deliberately restores lock records after remote failure. Any change to list movement or freeing can cause stale local lock state, duplicate unlocks, or lock leaks.

## Test and Build Signals
Build coverage requires SMB2 client support, file locking, SMB2 ioctl, and symlink/reparse definitions. Runtime signals include successful opens with and without `FILE_READ_ATTRIBUTES`, correct parsing of `STATUS_STOPPED_ON_SYMLINK`, resilient-handle ioctl behavior, and correct inode-number fallback.

Lock tests should cover cached and non-cached byte-range unlocks, batching at the computed maximum vector count, remote unlock failure restoration, process-owned versus flock/OFD lock matching, and replaying mandatory locks after reconnect.

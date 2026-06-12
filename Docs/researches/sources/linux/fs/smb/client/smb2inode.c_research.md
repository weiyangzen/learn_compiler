# Research: sources/linux/fs/smb/client/smb2inode.c

## Purpose
This file implements SMB2/SMB3 path and inode operations built around compounded open-operation-close requests. It supports path metadata queries, POSIX info queries, mkdir/rmdir/unlink, rename, hardlink, size and attribute updates, reparse-point creation/query, WSL EA inspection, and pending-delete rename flows.

## Important APIs and Data Structures
`smb2_compound_op()` is the central engine. It accepts a tree connection, path, open parameters, operation identifiers from `enum smb2_compound_ops`, optional input vectors, an optional existing `struct cifsFileInfo`, optional output vectors, and an optional dentry for lease-key reuse. It builds `SMB2_open_init()`, one or more query/set/ioctl operations, and `SMB2_close_init()` into a compound request.

`struct cifs_open_info_data` is the main metadata carrier. The file fills classic `file_all_info`, SMB3.1.1 POSIX info, POSIX owner/group SIDs, symlink targets, WSL EA data, reparse tags, and retained reparse ioctl response buffers.

Key helpers include `reparse_buf_ptr()`, `parse_posix_sids()`, `check_wsl_eas()`, `parse_create_response()`, `ea_unsupported()`, `free_rsp_iov()`, `file_create_options()`, and `utf16_smb2_path()`.

Public operations include `smb2_query_path_info()`, `smb2_mkdir()`, `smb2_mkdir_setinfo()`, `smb2_rmdir()`, `smb2_unlink()`, `smb2_rename_path()`, `smb2_create_hardlink()`, `smb2_set_path_size()`, `smb2_set_file_info()`, `smb2_create_reparse_inode()`, `smb2_query_reparse_point()`, and `smb2_rename_pending_delete()`.

## Control Flow
`smb2_compound_op()` chooses a channel, allocates per-call compound variables, optionally opens the path with a lease key taken from the inode, emits each requested operation, appends close when it opened the handle itself, sends the compound request, maps per-response errors, copies or parses output data, frees request buffers, optionally transfers response buffers to the caller, and retries replayable errors through `smb2_should_replay()`.

The metadata query path first tries a cached root directory handle when POSIX extensions are not active. Otherwise it sends query info or POSIX query info, optionally using an already open readable handle. On access denied for classic query info, it falls back to an open-query compound using `MAXIMUM_ALLOWED`. On reparse-related failure it reopens with `OPEN_REPARSE_POINT`, gets reparse data, and may query WSL EAs for non-POSIX mounts.

Mutation wrappers prepare a small input vector and delegate to `smb2_compound_op()`: mkdir is encoded in the create disposition/options, rmdir and unlink use disposition/delete-on-close patterns, rename and hardlink use UTF-16 destination names with `FILE_RENAME_INFORMATION` or `FILE_LINK_INFORMATION`, size updates send EOF info, and attribute updates send `FILE_BASIC_INFORMATION`.

Reparse creation creates an object with `OPEN_REPARSE_POINT`, sends `FSCTL_SET_REPARSE_POINT`, queries info, builds a local inode, and unlinks the intermediate server object if create succeeded but setting the reparse point failed.

## Dependencies
The file depends on CIFS VFS integration (`cifsfs.h`, `cifs_fs_sb.h`, inode helpers), CIFS core data structures and path helpers, SMB2 request init/free/send APIs, cached directory helpers, POSIX extension helpers, UTF-16 conversion, status constants, FSCTL definitions, open-handle lookup helpers, replay logic, tracepoints, and response-buffer ownership helpers.

It also depends on Linux kernel allocation, dentry/inode, pagecache, endian, overflow, and list/refcount conventions. `smb2glob.h` supplies the compound operation identifiers.

## Integration Points
This is a major integration layer between VFS path operations and SMB2 wire operations. Lookup/stat code consumes `smb2_query_path_info()`. Directory creation/removal and unlink/rename/hardlink/truncate/setattr paths call the corresponding wrappers. Reparse-point and symlink support connects to `smb2file.c` symlink parsing and to inode construction through `cifs_get_inode_info()` or `smb311_posix_get_inode_info()`.

The compound engine integrates with cached open handles through `cifs_get_readable_path()` and `cifs_get_writable_path()`, with cached root directory handles through `open_cached_dir()`, and with lease handling by optionally sending inode lease keys and retrying without them on `-EINVAL`.

## Risks
`smb2_compound_op()` is broad and stateful. It manages request vectors, response vectors, buffer ownership, retries, existing-handle versus self-opened-handle indexing, and per-command cleanup. Off-by-one mistakes in command/response indexing or ownership transfer can leak buffers, double free responses, or parse the wrong response.

Server-provided offsets and lengths are parsed for POSIX SIDs, WSL EAs, reparse data, and query info. The file has explicit bounds checks, but those paths are security-sensitive and should remain parser-driven rather than relying on structure casts alone.

Lease-key reuse is an optimization with hardlink caveats. The code retries without leases on invalid-parameter errors in several wrappers; new compound users that pass dentries need to preserve this behavior if they can hit hardlink lease-key mismatches.

The fallback logic in `smb2_query_path_info()` is subtle: access denied, unsupported reparse queries, DFS invalid-name handling, POSIX extensions, and WSL EA optionality all change the result. Reordering these branches can alter user-visible `stat()`, symlink, and special-file behavior.

## Test and Build Signals
Build coverage requires SMB2/SMB3 client support, POSIX extension structs, reparse/FSCTL definitions, cached directory support, and tracepoint declarations. Runtime signals include successful stat on root and non-root paths, POSIX and non-POSIX metadata queries, access-denied open-query fallback, symlink and reparse-point lookup, WSL special-file EA parsing, mkdir/rmdir/unlink, rename/hardlink, truncate, and setattr.

Focused tests should cover compound requests with and without an existing `cifsFileInfo`, replayable-error retry, invalid lease-key retry without dentry lease, response-buffer handoff for reparse queries, cleanup after failed reparse creation, and `smb2_rename_pending_delete()` setting `CIFS_INO_DELETE_PENDING` only after a successful compound operation.

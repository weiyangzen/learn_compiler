# Research: sources/linux/fs/fhandle.c

## Purpose
This file implements the file-handle syscalls `name_to_handle_at()` and `open_by_handle_at()`. It converts a resolved path into an exportfs file handle plus mount ID, and later decodes a user-supplied handle back into a path and open file.

## Important APIs/Data Structures
Key APIs are `do_sys_name_to_handle()`, `handle_to_path()`, `do_handle_open()`, `file_open_handle()`, `get_path_anchor()`, and `vfs_dentry_acceptable()`. It uses `struct file_handle`, `struct path`, `struct export_operations`, and `struct handle_to_path_ctx`. User-visible handle type flags include connectable and directory markers, which are stripped before passing the handle to filesystem decode code.

## Control Flow
`name_to_handle_at()` validates flags, resolves the name with `filename_lookup()`, and calls `do_sys_name_to_handle()`. That helper checks exportfs encode support, allocates a flexible `file_handle`, calls `exportfs_encode_fh()`, handles overflow via `-EOVERFLOW`, writes either legacy or unique mount ID, and copies the final handle to userspace.

`open_by_handle_at()` normalizes large-file flags and calls `do_handle_open()`. Decode first reads the fixed handle header, validates size/type, anchors decoding at a mount path from a fd, cwd, pidfs root, or nsfs root, then asks the filesystem-specific permission hook or the generic `may_decode_fh()`. It copies the variable handle bytes, reconstructs decode flags from user-visible handle bits, invokes `exportfs_decode_fh_raw()`, and opens the decoded path through exportfs `open()` or `file_open_root()`.

## Dependencies
The file depends on VFS path lookup, fd helpers, mount internals, exportfs encode/decode, capabilities, namespace roots, and user-copy helpers. It includes local `internal.h` and `mount.h`.

## Integration Points
Export-capable filesystems provide `s_export_op`. VFS open integrates through `FD_ADD()` and `file_open_root()`. Permission policy integrates with `CAP_DAC_READ_SEARCH`, `CAP_SYS_ADMIN`, idmapped mounts, and optional filesystem `export_operations.permission`.

## Risks
The riskiest paths are permission relaxation for directory handles, disconnected dentries, stale handles, and user-controlled handle sizes. The code bounds size by `MAX_HANDLE_SZ`, rejects invalid user flags, verifies subtree accessibility for connectable handles, and maps decode failures to `-ESTALE` except allocation failure.

## Test/Build Signals
Build coverage requires exportfs, namespace, and compat syscall declarations. Runtime signals include `-EOPNOTSUPP` for filesystems without encode support, `-EOVERFLOW` when the user buffer is too small, `-EPERM` for insufficient decode permissions, and `-ESTALE` for invalid or stale handles.

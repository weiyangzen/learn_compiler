# Research: sources/linux/fs/isofs/dir.c

## Purpose
This file implements directory enumeration and ISO9660 filename translation. It exposes directory file and inode operations for the isofs VFS integration.

## Important APIs and Data Structures
Public functions and objects are `isofs_name_translate`, `get_acorn_filename`, `isofs_dir_operations`, and `isofs_dir_inode_operations`. `do_isofs_readdir` is the core directory walker. It reads `struct iso_directory_record` entries, uses temporary storage for entries spanning buffer boundaries, and consults `struct isofs_sb_info` for Rock Ridge, Joliet, Acorn, hide, and associated-file behavior.

## Control Flow
`isofs_readdir` allocates a scratch page, splits it into a temporary filename buffer and directory-entry buffer, and invokes `do_isofs_readdir`. The walker reads directory blocks with `isofs_bread`, skips zero-length padding to the next ISO sector, validates directory record lengths, handles multi-extent records, emits `.` and `..`, filters hidden/associated files according to mount options, chooses a name source in Rock Ridge/Joliet/Acorn/normal order, and calls `dir_emit`.

## Dependencies
Dependencies include buffer-head block reads through `isofs_bread`, `isofs.h`, optional `CONFIG_JOLIET` name conversion, Rock Ridge filename extraction, VFS `dir_context`, and generic read-dir/lease helpers.

## Integration Points
`inode.c` assigns `isofs_dir_operations` and `isofs_dir_inode_operations` to directory inodes. `namei.c` mirrors much of the name translation logic for lookup consistency.

## Risks
Directory entries can span block buffers and may be malformed. Incorrect length validation or position advancement could skip entries, loop forever, or expose invalid names. Name selection must remain consistent with lookup and dentry comparison rules.

## Test and Build Signals
Tests should list directories on plain ISO9660, Rock Ridge, Joliet, Acorn-mapped, hidden-file, associated-file, and malformed-entry images. Signals include stable `ctx->pos` behavior and matching lookup/readdir names.

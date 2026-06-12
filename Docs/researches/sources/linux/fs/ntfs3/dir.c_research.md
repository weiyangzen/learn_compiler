# Research: sources/linux/fs/ntfs3/dir.c

## Purpose
This file implements ntfs3 directory-facing helpers: filename conversion between UTF-16 and NLS/UTF-8, directory lookup by Unicode name, directory enumeration, directory entry counting, empty-directory checks, and the directory file operations table.

## Important APIs/Data Structures
Key APIs are `ntfs_utf16_to_nls`, `ntfs_nls_to_utf16`, `dir_search_u`, `dir_is_empty`, and `ntfs_dir_operations`. Internal helpers include `put_utf16`, `_utf8s_to_utf16s`, `ntfs_dir_emit`, `ntfs_read_hdr`, `ntfs_readdir`, and `ntfs_dir_count`. Important structures include `struct cpu_str`, `struct ntfs_fnd`, `struct NTFS_DE`, `struct ATTR_FILE_NAME`, `struct INDEX_HDR`, and `struct INDEX_ROOT`.

## Control Flow
Name conversion uses the mounted NLS table when present, otherwise UTF-8/UTF-16 helpers with explicit surrogate-pair handling and maximum-length checks. `dir_search_u` allocates a find context if needed, calls `indx_find`, and converts a matching directory entry reference into an inode with `ntfs_iget5`. `ntfs_readdir` emits dot entries, loads subrecords if needed, enumerates root index entries, then walks used index allocation bits and reads index nodes. `ntfs_read_hdr` validates entry bounds and calls `ntfs_dir_emit`; `ntfs_dir_emit` filters DOS aliases, non-home references, root/self metadata, hidden files, and meta files before converting and emitting the name.

## Dependencies
The file depends on VFS directory APIs, file locks, NLS, `debug.h`, `ntfs.h`, and `ntfs_fs.h`. It integrates with index helpers, inode loading, option flags, and file operation helpers such as `ntfs_file_fsync`, `ntfs_file_open`, and ioctl handlers.

## Integration Points
Lookup and readdir paths use this file directly. Mount options such as `showmeta` and `nohidden` influence enumeration. Directory mutation versioning is used to restart enumeration after callers remove entries during a readdir loop.

## Risks
Directory enumeration intentionally avoids sorted traversal to prevent infinite loops on malformed trees. Corrupt index headers or entry sizes mark the inode bad. Name conversion can truncate or substitute characters depending on NLS behavior. Readdir-after-mutation behavior is best-effort because POSIX leaves the pattern unspecified.

## Test/Build Signals
Tests should cover UTF-8 and non-UTF-8 names, surrogate pairs, long names, lookup miss/hit cases, hidden/meta filtering, DOS-name skipping, directory mutation during enumeration, corrupt index entry bounds, `dir_is_empty`, and ioctl/open/fsync operation table linkage.

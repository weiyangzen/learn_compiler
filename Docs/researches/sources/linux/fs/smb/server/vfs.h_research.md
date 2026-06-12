# Research: sources/linux/fs/smb/server/vfs.h

## Purpose
Declares KSMBD's VFS abstraction layer and shared directory/stat structures used by SMB command handlers.

## Important APIs/Data Structures
Defines stream type constants, create option flags, `struct ksmbd_dir_info`, `struct ksmbd_readdir_data`, and `struct ksmbd_kstat`. Declares VFS APIs for create, mkdir, read, write, fsync, remove, link, getattr, rename, truncate, copy ranges, xattr handling, path lookup, empty-dir checks, fadvise, zero data, allocated range query, locks, security descriptor xattrs, DOS attribute xattrs, and POSIX ACL setup.

## Control Flow
Command handlers use this header as the boundary between SMB protocol processing and Linux filesystem operations. The API separates normal path lookup, remove-preparation lookup, and create-path lookup so callers can hold the right VFS locks/write access.

## Dependencies
Includes Linux file, fs, namei, xattr, POSIX ACL, Unicode headers, plus local ACL and xattr definitions.

## Integration Points
Used by SMB2 create/read/write/query/set info/ioctl handlers, ACL code, directory enumeration, and file-cache close paths.

## Risks
The API exposes many operations that require specific cleanup contracts: path references must be released, remove lookups require `ksmbd_vfs_kern_path_end_removing`, and allocated buffers from xattr getters must be freed by callers.

## Test/Build Signals
Builds catch API drift across SMB command handlers. Runtime coverage should exercise each VFS wrapper through SMB protocol operations rather than direct unit-only calls, because share config and connection state affect behavior.

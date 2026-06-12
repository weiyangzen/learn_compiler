# Research: sources/linux/fs/btrfs/reflink.h

## Purpose
This header declares the Btrfs file-range remap entry point used for reflink clone and dedupe operations. It gives the VFS-facing Btrfs file operations a narrow interface to the implementation in `reflink.c`.

## Important APIs/Data Structures
- `btrfs_remap_file_range()` is the only public symbol. It takes source and destination files, source and destination offsets, a length, and VFS remap flags.
- `struct file` is forward-declared, and `loff_t`/integer types come from Linux type headers.
- Supported flag handling is implemented in the C file for `REMAP_FILE_DEDUP` and `REMAP_FILE_ADVISORY`.

## Control Flow
VFS clone/dedupe calls enter Btrfs through `btrfs_remap_file_range()`. The implementation validates flags and inode constraints, locks the source/destination inodes and mmap semaphores, prepares ranges through Btrfs-specific writeback and generic VFS checks, then dispatches to either clone or dedupe logic.

## Dependencies
This header depends only on Linux basic types. Its function declaration depends semantically on VFS `struct file` and remap flag definitions provided by callers that include the broader filesystem headers.

## Integration Points
- Btrfs file operations expose clone and dedupe support through this function.
- The implementation integrates with inode locking, fscrypt compatibility checks, checksumming policy, writeback/ordered extents, extent replacement, and sync semantics.

## Risks
- The header hides all locking and validation details, so callers must treat the function as the complete operation and should not pre-assume Btrfs-specific range preparation.
- Any signature drift must be synchronized with the Btrfs file operation table and VFS remap expectations.

## Test/Build Signals
- Build success requires the declaration to match `reflink.c` and the file operation call site.
- Functional signals include successful `FICLONE`, `FICLONERANGE`, and dedupe operations through VFS interfaces, plus correct errors for invalid flags or incompatible files.

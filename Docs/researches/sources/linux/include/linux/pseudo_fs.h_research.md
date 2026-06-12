# Research: sources/linux/include/linux/pseudo_fs.h

## Purpose
Declares helpers for pseudo filesystems that do not correspond to persistent on-disk storage.

## Important APIs/Data Structures
The header exposes the pseudo filesystem context operations and mount helper declarations available to internal filesystem users.

## Control Flow
Callers use pseudo-fs helpers during filesystem registration or mount setup to create anonymous/special-purpose superblocks and inodes.

## Dependencies
Depends on VFS types such as filesystem context, super block, inode, and dentry definitions from the included filesystem headers.

## Integration Points
Used by internal kernel filesystems that present virtual objects rather than disk-backed files.

## Risks
Pseudo filesystems still participate in VFS lifetime, inode, and superblock rules; incorrect operation tables or private data handling can leak references.

## Test/Build Signals
Compile with virtual filesystem users. Runtime tests should mount or instantiate the pseudo filesystem and validate inode operations and cleanup.

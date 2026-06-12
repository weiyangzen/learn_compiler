# Research: sources/linux/fs/efs/efs.h

## Purpose
This header defines the in-memory and on-disk EFS filesystem structures, layout constants, helper accessors, and cross-file function prototypes.

## Important APIs/Data Structures
Key definitions include `EFS_BLOCKSIZE`, `efs_block_t`, `efs_ino_t`, `efs_extent`, `struct efs_dinode`, `struct efs_inode_info`, `struct efs_dentry`, and `struct efs_dir`. Helpers `INODE_INFO` and `SUPER_INFO` convert VFS objects to EFS-private state. The header declares directory operations, symlink address-space operations, inode lookup, block mapping, NFS export helpers, and parent lookup.

## Control Flow
There is no runtime control flow in the header. Its macros define how directory slot offsets and real offsets are interpreted, and its prototypes define the control handoffs among superblock, inode, directory, file, name lookup, and symlink files.

## Dependencies
It depends on Linux VFS types, user access definitions, and `linux/efs_fs_sb.h` for superblock-private state.

## Integration Points
Every EFS implementation file includes this header. It is the contract for translating SGI EFS on-disk extents and directory blocks into VFS inode, file, and dentry behavior.

## Risks
The `efs_extent` bitfield union is backed by explicit byte conversion in `inode.c`; direct use of bitfields without conversion would be endian-sensitive. Directory offset macros assume the historical EFS packed slot format. Changing block-size constants would affect all layout parsing.

## Test/Build Signals
Build signals include all EFS objects compiling against shared declarations. Runtime validation indirectly exercises these definitions through inode reads, extent mapping, directory listing, symlink resolution, statfs, and NFS filehandle conversion.

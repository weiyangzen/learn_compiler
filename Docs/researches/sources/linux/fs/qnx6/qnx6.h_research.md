# Research: sources/linux/fs/qnx6/qnx6.h

## Purpose
`qnx6.h` is the private header for the QNX6 filesystem implementation. It defines private superblock/inode state, typed on-disk endian wrappers, mount-option helpers, endian conversion helpers, and cross-file declarations.

## Important APIs/Data Structures
Key structures are `struct qnx6_sb_info` and `struct qnx6_inode_info`. Important helpers are `QNX6_SB()`, `QNX6_I()`, `test_opt()`, `fs64_to_cpu()`, `cpu_to_fs64()`, `fs32_to_cpu()`, `cpu_to_fs32()`, `fs16_to_cpu()`, and `cpu_to_fs16()`. It declares `qnx6_iget()`, `qnx6_lookup()`, `qnx6_mmi_fill_super()`, `qnx6_find_ino()`, and directory operation tables.

## Control Flow
The header's inline flow selects little-endian or big-endian conversion based on `sbi->s_bytesex`. Mount option helpers test flags stored in `s_mount_opt`.

## Dependencies
It includes VFS/pagecache declarations and QNX6 on-disk format definitions. It relies on `s_bytesex` being initialized during superblock probing before on-disk fields are interpreted.

## Integration Points
All QNX6 implementation files include this header. `inode.c` sets `s_bytesex`, block offsets, and private inode pointers; `dir.c` uses endian helpers and mount options; `super_mmi.c` uses the same conversion helpers while adapting MMI superblocks.

## Risks
Incorrect endian state would corrupt interpretation of every on-disk field. The bitwise typedefs help catch accidental raw use, but callers must consistently use conversion helpers.

## Test/Build Signals
Build signals include type-correct conversion of `__fs16`, `__fs32`, and `__fs64` fields. Runtime signals include correct mounting of both little-endian and detected big-endian QNX6 filesystems.

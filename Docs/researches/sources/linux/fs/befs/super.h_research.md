# Research: sources/linux/fs/befs/super.h

## Purpose
This header declares BeFS superblock loading and validation functions.

## Important APIs/Data Structures
Declared APIs are `befs_load_sb(struct super_block *sb, befs_super_block *disk_sb)` and `befs_check_sb(struct super_block *sb)`.

## Control Flow
There is no executable control flow. The implementation is in `super.c`.

## Dependencies
It depends on VFS superblock and BeFS disk superblock types being defined by includers.

## Integration Points
`linuxvfs.c` includes this header and calls both functions in the mount path.

## Risks
Callers must call `befs_load_sb` before `befs_check_sb` so byte order and in-memory fields are initialized. The header has no include guard, so duplicate inclusion should be avoided.

## Test/Build Signals
Build signals are prototype agreement with `super.c`. Runtime behavior is covered by BeFS mount validation.

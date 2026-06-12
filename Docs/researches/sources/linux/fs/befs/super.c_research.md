# Research: sources/linux/fs/befs/super.c

## Purpose
This file loads the BeFS disk superblock into in-memory state and validates core filesystem geometry and cleanliness.

## Important APIs/Data Structures
Public functions are `befs_load_sb` and `befs_check_sb`. They populate and validate `struct befs_sb_info` from `befs_super_block`, including magic values, block size/shift, allocation-group geometry, journal state, root directory, and indices addresses.

## Control Flow
`befs_load_sb` detects disk byte order from `fs_byte_order`, converts each superblock field to CPU format, and initializes `nls` to `NULL`. `befs_check_sb` verifies all three magic values, supported block sizes, page-size compatibility, block-size/shift consistency, warns on allocation-group shift mismatch, and rejects dirty or journal-nonempty volumes.

## Dependencies
It depends on BeFS endian helpers, page-size limits, error logging, and shared disk layout constants.

## Integration Points
`linuxvfs.c` calls these functions during `befs_fill_super` after reading the superblock block and before setting VFS block size or loading the root inode.

## Risks
If byte-order detection fails, subsequent conversions are undefined. The driver is read-only but still rejects dirty/journaled volumes, so mount behavior depends on BeOS cleaning state. Geometry checks do not fully validate every address field.

## Test/Build Signals
Runtime signals include mount rejection for bad magic, unsupported block sizes, block size larger than page size, inconsistent shift, or dirty journal state. Build signals are matching declaration in `super.h`.

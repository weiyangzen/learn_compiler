# Research: sources/linux/fs/ufs/swab.h

## Purpose
This header centralizes UFS on-disk byte-order conversion. UFS images may be little-endian or big-endian, and this file hides that choice behind filesystem-aware conversion helpers.

## Important APIs/Data Structures
The `BYTESEX_LE` and `BYTESEX_BE` constants describe the mounted image byte order stored in `UFS_SB(sb)->s_bytesex`. Inline helpers convert 64-, 32-, and 16-bit filesystem types: `fs64_to_cpu()`, `cpu_to_fs64()`, `fs32_to_cpu()`, `cpu_to_fs32()`, `fs16_to_cpu()`, and `cpu_to_fs16()`. The `fs32_add()`, `fs32_sub()`, `fs16_add()`, and `fs16_sub()` helpers update on-disk typed integers in place.

## Control Flow
Each helper branches on the superblock byte-sex flag and dispatches to the matching Linux endian conversion primitive. Add/sub helpers call endian-specific add routines and use negative deltas for subtraction.

## Dependencies
The helpers assume `UFS_SB()` is available from UFS private headers and that UFS on-disk integer typedefs such as `__fs64`, `__fs32`, and `__fs16` are defined by `ufs_fs.h`. They rely on standard Linux endian helpers like `le32_to_cpu()`, `be32_to_cpu()`, and their write-side equivalents.

## Integration Points
These helpers are used throughout UFS superblock parsing, cylinder-group handling, inode encoding, directory entry handling, and bitmap/counter updates. They are especially important in `super.c`, `util.c`, and `util.h`, where on-disk structures are read or updated directly.

## Risks
All conversion correctness depends on `s_bytesex` being set before any interpreted on-disk field is consumed. The header explicitly assumes only big-endian or little-endian UFS variants; unusual byte layouts would require coordinated changes beyond this file. In-place add/sub helpers cast typed filesystem pointers to endian-specific pointer types, so misuse on unaligned or wrong-width fields would be dangerous.

## Test/Build Signals
Build coverage comes from compiling UFS users of filesystem-typed fields under sparse/bitwise checks. Runtime signals include mounting both little-endian and big-endian UFS images and verifying superblock fields, free-space counters, directory entries, and inode metadata decode consistently.

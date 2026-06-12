# Research: sources/linux/include/uapi/linux/falloc.h

## Purpose
This header defines mode flags for `fallocate`, describing allocation, hole punching, range collapse/insert, zeroing, unsharing, and write-zeroes behavior.

## Important APIs/Data Structures
Flags include `FALLOC_FL_ALLOCATE_RANGE`, `FALLOC_FL_KEEP_SIZE`, `FALLOC_FL_PUNCH_HOLE`, `FALLOC_FL_COLLAPSE_RANGE`, `FALLOC_FL_ZERO_RANGE`, `FALLOC_FL_INSERT_RANGE`, `FALLOC_FL_UNSHARE_RANGE`, and `FALLOC_FL_WRITE_ZEROES`. There are no structs.

## Control Flow
The runtime flow is syscall based: userspace passes a mode bitmask plus offset and length to `fallocate`; the filesystem implementation validates allowed combinations and performs space allocation or file-layout transformation.

## Dependencies
The file is self-contained.

## Integration Points
It integrates with generic VFS fallocate handling, filesystem-specific implementations, sparse file tools, virtual disk managers, backup software, and copy-on-write filesystems.

## Risks
Many flags are mutually constrained. `PUNCH_HOLE` usually requires `KEEP_SIZE`, `COLLAPSE_RANGE` and `INSERT_RANGE` change file size and reject EOF-crossing ranges, `UNSHARE_RANGE` only applies to allocation mode, and `WRITE_ZEROES` cannot be combined with `KEEP_SIZE`. Filesystems may impose block-granularity constraints.

## Test/Build Signals
Compilation checks only macro visibility. Runtime tests should verify supported and unsupported flag combinations, file size changes, sparse extent behavior through FIEMAP, and filesystem-specific alignment errors.

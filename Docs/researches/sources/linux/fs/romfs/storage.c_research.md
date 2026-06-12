# Research: sources/linux/fs/romfs/storage.c

## Purpose
This file implements ROMFS storage access helpers for MTD and block-backed images. It provides bounded reads, bounded string length scanning, and filename comparison used by higher-level ROMFS directory and inode code.

## Important APIs and Data Structures
- `romfs_dev_read()` reads arbitrary bytes from the ROMFS image after checking image bounds.
- `romfs_dev_strnlen()` scans for a NUL byte up to a maximum length and image limit.
- `romfs_dev_strcmp()` compares a non-NUL-terminated caller string with a NUL-terminated string in the image.
- MTD helpers use `mtd_read()` through `ROMFS_MTD_READ`.
- Block helpers use `sb_bread()`, `struct buffer_head`, and ROMFS block constants `ROMBSIZE`/`ROMBSBITS`.

## Control Flow
The public helpers first verify `pos`, length, and image limits using `romfs_maxsize(sb)`. They then dispatch to MTD helpers if `sb->s_mtd` is present and MTD support was compiled, or block helpers if `sb->s_bdev` is present and block support was compiled. If no compiled backend matches the mounted superblock, they return `-EIO`.

MTD reads call `mtd_read()` and require the requested byte count to be fully returned. MTD string scanning reads small 16 or 17 byte segments to find terminators or compare names including the trailing NUL. Block reads copy across ROMFS block boundaries with `sb_bread()`. Block string comparison handles the special case where the terminating NUL lands at the first byte of the next block.

## Dependencies
The file depends on Kconfig providing at least one of `CONFIG_ROMFS_ON_MTD` or `CONFIG_ROMFS_ON_BLOCK`, enforced by a compile-time `#error`. It uses MTD superblock APIs, buffer-head block I/O, ROMFS constants, and `romfs_maxsize()` from `internal.h`.

## Integration Points
Higher-level ROMFS code calls these helpers for superblock parsing, inode metadata, file data, and directory name lookup. Kconfig and the Makefile decide which backend-specific helper bodies are compiled. `mmap-nommu.c` handles direct MTD mappings separately; normal reads still route through this file.

## Risks
Partial MTD reads are treated as `-EIO`, which is correct for filesystem integrity but may surface hardware/device issues directly. String comparison must include the on-image trailing NUL to avoid prefix matches. Block helpers rely on `BUG_ON()` for an internal alignment invariant when the terminator should be in the next block. All public entry points trust `romfs_maxsize(sb)` to reflect the valid image extent.

## Test and Build Signals
Build signals include block-only, MTD-only, and both-backend configurations. Runtime tests should read files crossing ROMFS block boundaries, scan names at block boundaries, compare exact names and prefix mismatches, reject oversized names with `-ENAMETOOLONG`, reject out-of-image reads with `-EIO`, and verify MTD short reads are reported as I/O errors.

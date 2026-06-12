# Research: sources/linux/fs/gfs2/aops.h

## Purpose
Declares the small cross-file interface for GFS2 address-space support.

## Important APIs and Data Structures
- `adjust_fs_space()` recalculates filesystem space after grow/rindex changes.
- `gfs2_jdata_writeback()` writes journaled-data folios to the log.

## Control Flow
The header has no executable flow. It provides prototypes for functions implemented in `aops.c`.

## Dependencies
Includes `incore.h` for GFS2 in-core structures and relies on Linux `struct inode`, `struct address_space`, and `struct writeback_control` declarations being available through included headers.

## Integration Points
Used by GFS2 files that need to trigger statfs adjustment or journaled-data writeback without depending on the entire `aops.c` implementation.

## Risks
Small header, low algorithmic risk. The main risk is prototype drift against `aops.c` or use without required glock/transaction context by callers.

## Test and Build Signals
Build success for callers is the primary signal. Runtime behavior is covered by `adjust_fs_space()` and journaled-data writeback paths described in `aops.c`.

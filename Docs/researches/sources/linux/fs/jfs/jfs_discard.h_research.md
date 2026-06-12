# Research: sources/linux/fs/jfs/jfs_discard.h

## Purpose
This header declares the JFS discard/TRIM interface used by ioctl and allocation-map code.

## Important APIs/Data Structures
It forward-declares `struct fstrim_range` and declares `jfs_issue_discard` plus `jfs_ioc_trim`.

## Control Flow
There is no runtime control flow. The header simply exposes discard helpers to callers without requiring them to include the full block-layer or trim implementation details.

## Dependencies
The function signatures depend on kernel `struct inode`, `u64`, and `struct fstrim_range` types being visible to the compiler through surrounding includes.

## Integration Points
`ioctl.c` includes this header for FITRIM handling. `jfs_dmap.c` includes it for online discard during block free and for explicit trimming of allocation-group ranges.

## Risks
The header does not provide stubs, so all builds that compile callers must also compile `jfs_discard.c`, which the JFS Makefile does unconditionally for JFS. Signature drift would break ioctl or dmap integration.

## Test/Build Signals
Successful JFS builds should link callers against `jfs_issue_discard` and `jfs_ioc_trim`. FITRIM and online discard runtime tests exercise the declarations indirectly.

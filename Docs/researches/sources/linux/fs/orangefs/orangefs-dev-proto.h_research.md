# Research: sources/linux/fs/orangefs/orangefs-dev-proto.h

## Purpose
This header defines operation type constants and shared device-protocol limits for communication between the OrangeFS kernel module and userspace daemon. It also pulls together upcall and downcall structure definitions.

## Important APIs and Data Structures
Important constants include `ORANGEFS_VFS_OP_INVALID`, `ORANGEFS_VFS_OP_FILE_IO`, `LOOKUP`, `CREATE`, `GETATTR`, `REMOVE`, `MKDIR`, `READDIR`, `SETATTR`, `SYMLINK`, `RENAME`, `STATFS`, `TRUNCATE`, `RA_FLUSH`, `FS_MOUNT`, `FS_UMOUNT`, xattr operations, `PARAM`, `PERF_COUNT`, `CANCEL`, `FSYNC`, `FSKEY`, `READDIRPLUS`, and `FEATURES`. It also defines `ORANGEFS_FEATURE_READAHEAD`, `ORANGEFS_MAX_DEBUG_STRING_LEN`, and `ORANGEFS_MAX_DIRENT_COUNT_READDIR`.

## Control Flow
The header has no executable flow. Runtime code writes these operation constants into upcalls, userspace returns matching downcall types, and dispatch/debug code uses the constants to select behavior and names.

## Dependencies
The header includes `upcall.h` and `downcall.h`, making it dependent on both request and response ABI structures plus protocol sizing constants from adjacent OrangeFS headers.

## Integration Points
Operation constants are used across `orangefs-cache.c`, `devorangefs-req.c`, `file.c`, `inode.c`, `namei.c`, `dir.c`, `sysfs.c`, and `debugfs.c`. The feature flag gates readahead sysfs operations and file release behavior.

## Risks
This is a shared ABI. Changing numeric operation values, max debug string length, or readdir count can break compatibility with userspace clients. The comment requiring multiples of 8 reflects 32/64-bit layout sensitivity.

## Test and Build Signals
Build validation is successful inclusion with upcall/downcall definitions. Runtime validation includes protocol version negotiation, operation dispatch for each constant, feature detection through `ORANGEFS_VFS_OP_FEATURES`, and compatibility with existing userspace daemon binaries.

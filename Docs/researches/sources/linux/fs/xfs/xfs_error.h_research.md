# Research: sources/linux/fs/xfs/xfs_error.h

## Purpose
Declares XFS error/corruption reporting helpers, debug error-injection interfaces, and panic tag constants.

## Important APIs/Data Structures
The header declares generic error and corruption reporters for buffers and inodes, plus macros `XFS_ERROR_REPORT` and `XFS_CORRUPTION_ERROR` that capture source location and caller. It defines error levels `XFS_ERRLEVEL_OFF`, `LOW`, and `HIGH`, dump length, debug errortag functions/macros, and panic tag bits such as `XFS_PTAG_ERROR_REPORT`, `XFS_PTAG_SHUTDOWN_CORRUPT`, and `XFS_PTAG_VERIFIER_ERROR`.

## Control Flow
The header supplies conditional behavior: debug builds expose errortag sysfs and test/delay APIs, while non-debug builds compile them to false/no-op or `-ENOSYS`. Reporting functions are implemented in `xfs_error.c`.

## Dependencies
Forward-declares `struct xfs_mount`; consumers also need XFS buffer, inode, and fail-address types. Panic tag strings integrate with XFS alert/panic infrastructure.

## Integration Points
Included by verifiers, log recovery, quota code, transaction code, and metadata validation paths. The macros standardize callsite reporting across the filesystem.

## Risks
Panic tag bit assignments are externally tunable through XFS sysctl behavior and should remain stable. Non-debug stubs mean code must not rely on errortag side effects unless under `DEBUG`.

## Test/Build Signals
Build signals include correct debug/non-debug conditional compilation. Runtime signals include consistent corruption logs, optional hex dumps/stack traces, and errortag injection availability in debug kernels.

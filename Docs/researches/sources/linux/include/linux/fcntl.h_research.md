# Research: sources/linux/include/linux/fcntl.h

## Purpose
This header defines kernel-side open and fcntl validation masks plus command-classification helpers.

## Important APIs/Data Structures
`VALID_OPEN_FLAGS` and `VALID_RESOLVE_FLAGS` define accepted `open`/`openat2` flag sets. `OPEN_HOW_SIZE_VER0` and `OPEN_HOW_SIZE_LATEST` encode ABI structure sizing. `force_o_largefile()` and the `IS_GETLK*`, `IS_SETLK*`, and `IS_SETLKW*` macros classify lock commands across native and compat configurations.

## Control Flow
There are no functions, but open syscall paths use these masks to reject unsupported flags and fcntl paths use command macros to dispatch lock operations.

## Dependencies
It includes `linux/stat.h` and `uapi/linux/fcntl.h`.

## Integration Points
VFS open, openat2 resolve handling, file-lock fcntl dispatch, and compatibility syscall handling integrate through these macros.

## Risks
Flag masks are ABI-sensitive. Accidentally accepting unknown bits can mask user bugs, while rejecting valid bits can break userspace.

## Test/Build Signals
Build signals include native and compat fcntl/open syscall code. Runtime tests should cover open flag validation, `openat2` resolve flags, large-file behavior, and 32/64-bit lock command classification.

# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/fcntl.h

## Purpose

`fcntl.h` extends architecture `fcntl` definitions with Linux-specific file-control commands, file seals, write-lifetime hints, directory notification masks, special dirfd values, and `*at()` syscall flags. This perf-local UAPI header supports syscall argument decoding while preserving Linux ABI names and numbers.

## Important APIs and Data Structures

- Linux `fcntl()` commands include `F_SETLEASE`, `F_GETLEASE`, `F_NOTIFY`, `F_DUPFD_QUERY`, `F_CREATED_QUERY`, `F_CANCELLK`, `F_DUPFD_CLOEXEC`, pipe-size commands, seal commands, write-lifetime hint commands, and delegation commands.
- Seal flags include `F_SEAL_SEAL`, `F_SEAL_SHRINK`, `F_SEAL_GROW`, `F_SEAL_WRITE`, `F_SEAL_FUTURE_WRITE`, and `F_SEAL_EXEC`.
- Write-lifetime hints include `RWH_WRITE_LIFE_NOT_SET`, `NONE`, `SHORT`, `MEDIUM`, `LONG`, and `EXTREME`, plus the legacy alias `RWF_WRITE_LIFE_NOT_SET`.
- `struct delegation` carries `d_flags`, lock `d_type`, and padding for `F_GETDELEG` / `F_SETDELEG`.
- `DN_*` masks define dnotify events for access, modify, create, delete, rename, attributes, and multishot mode.
- `AT_*` constants define special descriptors (`AT_FDCWD`, pidfs/nsfs roots, invalid sentinel), generic path lookup flags, statx sync flags, recursive operation, and syscall-specific flags for rename, access, unlink, file handles, and exec checks.

## Control Flow

Userspace supplies these constants to `fcntl()` or `*at()` syscalls. Kernel code dispatches commands based on the `F_*` value, then interprets the third argument as a scalar, bitmask, or `struct delegation` depending on the command. For `*at()` syscalls, the dirfd and flag fields shape pathname resolution, link following, stat synchronization, and syscall-specific operations.

## Dependencies

The file includes `<asm/fcntl.h>` for architecture base constants such as `F_LINUX_SPECIFIC_BASE`, `<linux/openat2.h>` for openat2-adjacent path ABI context, and `<linux/types.h>` for fixed-width UAPI types used by `struct delegation`.

## Integration Points

Perf trace integrates these names when decoding `fcntl`, `openat`, `statx`, `renameat2`, `unlinkat`, `faccessat`, `name_to_handle_at`, and similar syscall arguments. The special pidfd and namespace descriptor values also intersect process, pidfs, and nsfs interfaces.

## Risks

Many `AT_*` values intentionally overlap for different syscalls; a decoder must use syscall context before assigning names. Reserved negative fd ranges must not be treated as ordinary descriptors. Seal and write-lifetime values are ABI-stable, and new flags must avoid colliding with generic or per-syscall flag spaces.

## Test and Build Signals

Build signals include successful preprocessing with the local architecture `asm/fcntl.h` and type headers. Runtime signals include perf trace rendering command-specific flags correctly, especially overlapping `AT_EACCESS`, `AT_REMOVEDIR`, and `AT_HANDLE_FID`, and tests that unknown or reserved flag bits remain visible rather than being silently mislabeled.

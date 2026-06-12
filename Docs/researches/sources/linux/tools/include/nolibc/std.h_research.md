# Research: sources/linux/tools/include/nolibc/std.h

## Purpose

`std.h` defines nolibc's common scalar system types. It provides the typedef foundation used by syscall wrappers and libc-like structures.

## Important APIs and Data Structures

Important typedefs include `dev_t`, `ino_t`, `mode_t`, `pid_t`, `uid_t`, `gid_t`, `nlink_t`, `off_t`, `blksize_t`, `blkcnt_t`, and `time_t`.

## Control Flow

There is no runtime flow. The header establishes type aliases at compile time.

## Dependencies

It includes `stdint.h`, `stddef.h`, and `<linux/types.h>`, relying on nolibc fixed-width types and Linux kernel time types.

## Integration Points

`types.h`, syscall wrappers, `sys/stat.h`, `dirent.h`, and many public headers include this file for shared type names.

## Risks

The typedefs are intentionally simple and must match the Linux UAPI ABI expected by the wrappers. Any mismatch in width or signedness can corrupt syscall arguments or public structures.

## Test and Build Signals

Signals include compile-time size checks for public structures, syscall wrapper builds across 32-bit and 64-bit targets, and tests using stat, dirent, wait, and time APIs.

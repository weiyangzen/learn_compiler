# Research: sources/linux/tools/include/nolibc/sys/sysmacros.h

## Purpose

`sys/sysmacros.h` implements device-number packing and unpacking helpers for nolibc.

## Important APIs and Data Structures

Important APIs are inline `__nolibc_makedev()`, `__nolibc_major()`, and `__nolibc_minor()`, exposed as `makedev()`, `major()`, and `minor()`.

## Control Flow

The helpers perform bit shifts and masks to encode major and minor numbers into Linux `dev_t` layout and decode them back.

## Dependencies

The header includes `../nolibc.h` and `../std.h` for `dev_t`.

## Integration Points

`sys/stat.h` uses `makedev()` when translating `struct statx` device fields into nolibc `struct stat`.

## Risks

The bit layout must match Linux's UAPI device-number encoding. Incorrect masks would silently corrupt `st_dev` or `st_rdev` values.

## Test and Build Signals

Signals include round-trip major/minor tests, stat device-field checks, and builds on 32-bit and 64-bit targets using the same `dev_t` layout.

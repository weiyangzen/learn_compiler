# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_interceptors_ioctl_netbsd.inc

## Purpose
This include file describes how NetBSD `ioctl` requests should be interpreted by sanitizer interceptors so the runtime can mark user buffers as read or written correctly around `ioctl` calls.

## Important APIs/Data Structures
- `struct ioctl_desc { req, type, size, name }`
- Static table state: `ioctl_table`, `ioctl_table_size`, `ioctl_initialized`
- `ioctl_table_fill`, `ioctl_init`, `ioctl_table_lookup`, `ioctl_decode`, `ioctl_lookup`
- Interceptor helpers `ioctl_common_pre` and `ioctl_common_post`

## Control Flow
- `ioctl_table_fill` populates a large static table of known request IDs and buffer semantics from many kernel header families
- `ioctl_init` fills, sorts, and validates that table, aborting on duplicates or unsorted entries
- `ioctl_lookup` first searches for exact matches, then retries with stripped size bits for requests whose encoded size varies
- `ioctl_common_pre` marks input buffers as readable before the real syscall
- `ioctl_common_post` marks output buffers as written afterward, with custom handling for `SIOCGIFCONF`

## Dependencies
- `sanitizer_flags.h` is directly included here
- The file assumes surrounding interceptor infrastructure supplies `Sort`, `Printf`, `Die`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `IOC_*` macros, and `IOCTL_*` constants

## Integration Points
This file is meant to be included into the common interceptor implementation on NetBSD when `handle_ioctl` behavior is enabled. It is part of the correctness layer for pointer poisoning/unpoisoning around ioctl boundaries.

## Risks
- The table is large and maintenance-heavy; missing or stale entries can produce false positives or false negatives in interceptors.
- The logic treats `READWRITE` and `WRITE` similarly per the file comment, which is an acknowledged simplification.

## Test/Build Signals
- Strong runtime validation: duplicate request IDs abort initialization.
- `#if SANITIZER_NETBSD` shows this is a target-specific augmentation, not shared generic logic.

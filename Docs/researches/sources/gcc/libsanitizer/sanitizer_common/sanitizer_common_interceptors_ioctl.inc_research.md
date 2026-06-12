# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_ioctl.inc

## Purpose
This file teaches common sanitizer interceptors how to reason about `ioctl` requests. It maps request numbers to directional metadata so interceptors can decide whether an `ioctl` argument is read by the kernel, written by the kernel, both, or needs custom handling.

## Important APIs/Data Structures
`ioctl_desc` is the core descriptor, holding the request id, direction kind, byte size, and human-readable name. The large `ioctl_table` and `ioctl_table_fill()` encode known requests, while `ioctl_init`, `ioctl_request_fixup`, `ioctl_table_lookup`, `ioctl_decode`, `ioctl_lookup`, `ioctl_common_pre`, and `ioctl_common_post` provide lookup and annotation logic.

## Control Flow
Initialization is lazy: `ioctl_init` fills the static table, sorts it, and aborts on duplicates. At runtime, callers normalize tricky requests such as `EVIOCGBIT` and `EVIOCGABS`, look up a descriptor from the curated table or decode one from `_IOC` bits, then run the pre/post helpers. Those helpers dispatch to read-range or write-range marking based on the descriptor and handle `SIOCGIFCONF` as a special custom case.

## Dependencies
The include depends on platform request constants from `sanitizer_platform_limits_posix.h` and flags from `sanitizer_flags.h`, plus sanitizer utilities such as `Sort`, `Die`, `CHECK`, and the common interceptor range-marking macros.

## Integration Points
A higher-level `ioctl` interceptor includes this file and delegates argument classification to it before calling the real syscall or libc wrapper. The table also couples to the platform-limits layer through numerous `struct_*_sz` constants that reflect kernel ABI layout.

## Risks
The request table is hand-maintained and capped at `ioctl_table_max = 500`, so new or conflicting request ids can age out of the curated path. The comment notes that `READWRITE` is still treated like write-only from the sanitizer perspective, and only a small number of custom `ioctl` payloads get bespoke logic. That makes ABI drift and under-specified bidirectional buffers the main correctness risks.

## Test/Build Signals
The whole file is excluded on NetBSD with `#if !SANITIZER_NETBSD` and heavily specialized by OS feature macros. The strongest built-in validation signal is the duplicate/unsorted table check in `ioctl_init`, which will print conflicting request ids and abort during runtime setup.

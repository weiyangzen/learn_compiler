# Research: sources/linux/include/uapi/asm-generic/stat.h

## Purpose
This header defines generic userspace file status structures for architectures using the generic stat ABI. It exposes `struct stat`, conditionally exposes `struct stat64`, and advertises nanosecond timestamp fields through `STAT_HAVE_NSEC`.

## Important APIs and Data Structures
`struct stat` contains device, inode, mode, link count, uid/gid, rdev, size, block size, allocated block count, access/modification/change timestamps, nanosecond timestamp parts, and reserved fields. `struct stat64` is defined for non-64-bit word-size architectures or architectures that request it through `__ARCH_WANT_STAT64`; it uses explicit 64-bit fields for device, inode, rdev, file size, and block count.

## Control Flow
The header is compile-time only. `#if __BITS_PER_LONG != 64 || defined(__ARCH_WANT_STAT64)` controls whether `struct stat64` is visible. Comments describe the intended convention: 64-bit architectures use `stat`, while 32-bit architectures use `stat64`.

## Dependencies
It includes `asm/bitsperlong.h` to select layout based on machine word size. It relies on standard UAPI integer-size assumptions rather than including broader type headers.

## Integration Points
The structures are used by stat-family syscalls and libc wrappers, including architecture-specific mappings from `newfstatat`, `fstat`, and stat64 variants. Filesystem code fills these fields through kernel stat conversion paths before copying to userspace.

## Risks
This file is explicitly ABI-frozen. Padding and timestamp field sizes cannot be changed without breaking binaries. The 32-bit and 64-bit syscall selection in `unistd.h` must agree with the structures visible here. Time-size and inode-size truncation are long-term compatibility concerns for older userspace.

## Test and Build Signals
Signals include UAPI compile checks on 32-bit and 64-bit targets, libc structure offset tests, stat syscall selftests, filesystem regression tests that validate large inode and large-file reporting, and compat tests for `stat64` layout.

# Research: sources/linux/arch/s390/include/uapi/asm/stat.h

## Purpose
This header defines the s390 userspace layout of `struct stat`.

## Important APIs/data structures
The only exported structure is `struct stat`, with device, inode, link count, mode, uid/gid, size, timestamp, block-size, and block-count fields arranged in the s390 ABI order. `STAT_HAVE_NSEC` advertises nanosecond timestamp fields.

## Control flow
There is no executable logic. Syscalls that return file metadata populate this structure, and libc/application code consumes it according to the exact field order defined here.

## Dependencies
The file is standalone and does not include helper headers.

## Integration points
It integrates with file-stat syscalls, libc wrappers, filesystem test suites, and any binary tooling that parses raw s390 `stat` results.

## Risks
This is a fixed ABI structure. Reordering or resizing fields would break userspace. Timestamp handling is especially sensitive because the file explicitly exposes nanosecond companions for the three time fields.

## Test/build signals
No tests are embedded here. Correctness is signaled by stable structure size/layout and successful stat-family syscall interoperability with userspace.

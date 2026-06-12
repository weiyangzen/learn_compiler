# Research: sources/linux/include/linux/dirent.h

## Purpose
This header defines the kernel-visible layout of `struct linux_dirent64`, the record format used for 64-bit directory entries returned by getdents-style system calls.

## Important APIs/Data Structures
`struct linux_dirent64` contains inode number `d_ino`, offset `d_off`, record length `d_reclen`, entry type `d_type`, and a flexible `d_name[]` field for the filename.

## Control Flow
Filesystem directory iteration code fills a sequence of variable-length records in userspace buffers. Consumers advance by `d_reclen` until the syscall result length is consumed.

## Dependencies
The structure uses fixed-width kernel types such as `u64`, `s64`, `unsigned short`, and `unsigned char`.

## Integration Points
This is an ABI structure, so it integrates with syscall implementations and userspace libc wrappers expecting the Linux getdents64 layout.

## Risks
Because it is ABI, field order, sizes, and alignment must not change. Callers must validate record lengths to avoid walking beyond the user buffer.

## Test/Build Signals
Signals include syscall ABI tests for directory enumeration, mixed filesystem directory types, long filenames, and compatibility checks that user-visible struct layout remains stable.

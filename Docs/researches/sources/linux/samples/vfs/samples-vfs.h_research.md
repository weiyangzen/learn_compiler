# Research: sources/linux/samples/vfs/samples-vfs.h

## Purpose
`samples-vfs.h` provides userspace fallback definitions for VFS sample programs that exercise newer mount APIs not necessarily present in system libc headers.

## Important APIs/data structures
It defines `die_errno`, `struct statmount`, `struct mnt_id_req`, `struct mnt_ns_info`, mount namespace ioctl numbers, syscall numbers for `listmount` and `statmount`, statmount mask bits, mount attribute bits, and selected legacy mount propagation/superblock flags.

## Control flow
There is no runtime control flow beyond the `die_errno` macro, which prints file, line, function, errno text, and exits. Most definitions are guarded by `#ifndef` so real UAPI headers can override them.

## Dependencies
It depends on `<linux/types.h>`, `<sys/ioctl.h>`, `<sys/syscall.h>`, and programs including standard I/O and exit declarations before using `die_errno`.

## Integration points
`mountinfo.c` and `test-list-all-mounts.c` consume the structs, masks, syscall numbers, and ioctls. The header bridges generated kernel UAPI definitions and older host userspace headers.

## Risks
Fallback syscall numbers are architecture-sensitive and assume the generic numbering used by these samples. Struct layout must stay synchronized with kernel UAPI, especially for size-versioned requests.

## Test/build signals
Successful compilation of the VFS samples is the primary signal. Runtime validation occurs when `statmount`, `listmount`, and namespace ioctls accept the request sizes and masks.

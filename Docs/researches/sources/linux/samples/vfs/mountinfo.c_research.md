# Research: sources/linux/samples/vfs/mountinfo.c

## Purpose
`mountinfo.c` is a userspace sample that reconstructs `/proc/self/mountinfo`-style output using pidfds, mount namespace ioctls, `listmount()`, and `statmount()`.

## Important APIs/data structures
Local wrappers build `struct mnt_id_req` and call `__NR_statmount` and `__NR_listmount`. `struct statmount` and mount namespace ioctls come from `samples-vfs.h`. Output helpers translate mount attributes, propagation flags, and superblock flags.

## Control flow
`main()` parses `-e`, `-p`, `-r`, and `-h`, opens a pidfd for the chosen PID, obtains a mount namespace fd, retrieves `mnt_ns_id`, and dumps mounts. `dump_mounts()` repeatedly calls `listmount()` in batches using `last_mnt_id`; `dump_mountinfo()` calls `statmount()` and formats one line. Recursive mode advances through namespaces with `NS_MNT_GET_NEXT`.

## Dependencies
It depends on libc syscall/ioctl support, `pidfd_open`, mount namespace ioctls, the new mount query syscalls, and constants from `samples-vfs.h`.

## Integration points
The program links the sample header definitions to kernel mount APIs and provides a human-readable compatibility view similar to procfs mountinfo.

## Risks
The fixed `STATMOUNT_BUFSIZE` may be insufficient for unusually large string payloads. It uses `alloca()`, assumes syscall numbers are available, and exits on pidfd or namespace errors.

## Test/build signals
Build via the VFS sample makefile. Runtime success is visible as mountinfo-formatted lines; failures report `pidfd_open`, `PIDFD_GET_MNT_NAMESPACE`, `NS_MNT_GET_INFO`, `listmount`, or `statmount` errors.

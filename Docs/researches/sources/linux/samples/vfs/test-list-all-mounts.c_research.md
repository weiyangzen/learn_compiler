# Research: sources/linux/samples/vfs/test-list-all-mounts.c

## Purpose
`test-list-all-mounts.c` is a userspace sample that enumerates mounts across mount namespaces and prints selected `statmount()` fields, including idmapped mount mappings when available.

## Important APIs/data structures
It uses `sys_pidfd_open()` from the pidfd selftest header, namespace ioctls from `samples-vfs.h`, `struct mnt_id_req`, `struct mnt_ns_info`, and dynamically sized `struct statmount` buffers.

## Control flow
`main()` opens a pidfd for itself, obtains its mount namespace fd, reads namespace info, then loops through `listmount()` batches of ten mount IDs. For each mount ID it calls `sys_statmount()`, which retries with larger buffers on `EOVERFLOW`, prints basic fields and optional UID/GID maps, then advances to the next namespace with `NS_MNT_GET_NEXT`.

## Dependencies
It depends on pidfd selftest helpers, `listmount`, `statmount`, mount namespace ioctls, generated UAPI headers, and standard allocation/string functions.

## Integration points
The sample ties pidfd namespace discovery to the new mount query APIs and shows how statmount string offsets and arrays are consumed.

## Risks
It exits on namespace setup failures, but per-mount `statmount` failures are reported and skipped. The `goto next` loop is easy to misread but preserves namespace iteration and mount pagination state.

## Test/build signals
Build through the VFS sample makefile. Runtime success prints namespace headers, mount records, optional idmaps, and a final completion message.

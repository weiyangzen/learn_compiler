# Research: sources/linux/tools/testing/selftests/filesystems/statmount/statmount.h

## Purpose
This header provides local syscall wrappers and allocation helpers for `statmount()` and `listmount()` selftests.

## Important APIs/Data Structures
It defines fallback syscall numbers for multiple architectures, `STATMOUNT_BUFSIZE`, `statmount()`, `listmount()`, `statmount_alloc()`, and `statmount_alloc_by_fd()`. Both syscalls use `struct mnt_id_req`.

## Control Flow
`statmount()` fills `mnt_id_req` for id-based, namespace-id-based, or fd-based queries depending on `STATMOUNT_BY_FD` and `mnt_ns_id`. `listmount()` fills cursor state in `param`. Allocation helpers retry with doubled buffers on `EOVERFLOW`.

## Dependencies
It depends on `<linux/mount.h>`, `<asm/unistd.h>`, syscall availability, errno, malloc/free, and the kernel ABI layout of `struct mnt_id_req` and `struct statmount`.

## Integration Points
Many filesystem selftests include this header to introspect mount ids, namespace ids, mount strings, and mount trees.

## Risks
Hardcoded fallback syscall numbers must track architecture ABI assignments. Allocation helpers return NULL on both allocation failure and syscall failure, requiring callers to inspect errno carefully.

## Test/Build Signals
There is no standalone test for the header; successful compilation and execution of statmount, mount-notify, fsmount_ns, open_tree_ns, and move_mount tests exercise it.

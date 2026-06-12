# Research: sources/linux/include/linux/ipc.h

## Purpose
This header defines the kernel-private IPC permission wrapper used by System V IPC objects. It adapts UAPI IPC permissions into kernel objects with namespace, key lookup, lifetime, and security metadata.

## Important APIs and Data Structures
The central structure is `struct kern_ipc_perm`. It contains a spinlock, deletion state, mode bits, key, owning `uid`/`gid` values, creator credentials, sequence number, security pointer, namespace pointer, and rhashtable linkage through `khtnode`.

## Control Flow
IPC object code embeds or owns `kern_ipc_perm` entries, then uses the fields while allocating IDs, checking permissions, deleting objects, and participating in namespace-scoped lookup tables. This header itself has no functions; it supplies the shared object shape.

## Dependencies
It includes `uapi/linux/ipc.h` for user-visible IPC constants and `linux/rhashtable-types.h` for hash-table node linkage. It also depends on kernel credential types and locking types from included headers.

## Integration Points
The structure is consumed by SysV message queues, semaphores, and shared memory implementations, and links those objects to `struct ipc_namespace`.

## Risks
Permission and deletion fields are concurrency-sensitive; incorrect locking around `lock` or stale `deleted` state can expose use-after-free or authorization bugs. Namespace and sequence fields must stay consistent with IPC ID allocation.

## Test/Build Signals
Build signals come from SysV IPC configurations. Tests should cover permission checks, namespace isolation, object deletion races, and checkpoint/restore ID behavior where enabled.

# Research: sources/linux/include/uapi/linux/nsfs.h

## Purpose
This header defines ioctl and structure ABI for namespace file descriptors exposed through nsfs. It lets userspace inspect namespace ownership, type, IDs, mount namespace metadata, and translate PIDs across PID namespaces.

## Important APIs/Data Structures
The `NS_GET_*` ioctl macros cover owner user namespace, parent namespace, namespace type, owner UID, namespace IDs, and PID/TGID translation. `struct mnt_ns_info` carries mount namespace size/version, mount count, and namespace ID. `struct nsfs_file_handle` records namespace ID, type, and inode number. `struct ns_id_req` is a versioned request shape for `statns(2)` and `listns(2)` style namespace ID operations. Enums define init namespace inode constants, init namespace IDs, and namespace type bit values corresponding to `CLONE_NEW*`.

## Control Flow
Userspace opens or receives a namespace file descriptor and issues nsfs ioctls against it. Simple ioctls return new namespace fds or scalar metadata. Mount namespace iteration uses `NS_MNT_GET_INFO`, `NS_MNT_GET_NEXT`, and `NS_MNT_GET_PREV` with `struct mnt_ns_info`. Newer namespace ID operations populate `struct ns_id_req`, including size and filter fields, to allow version-aware kernel parsing.

## Dependencies
The header includes `<linux/ioctl.h>` and `<linux/types.h>`. Namespace type values mirror clone flags, but this header encodes them directly as UAPI enum constants.

## Integration Points
This ABI is consumed by container runtimes, namespace inspection tools, checkpoint/restore tooling, and procfs/nsfs consumers that need stable namespace identity rather than path strings. It integrates with namespace file descriptors from `/proc/<pid>/ns/*`, pidfds, and namespace-related syscalls.

## Risks
Versioned structs require userspace to set `size` correctly. PID translation ioctls depend on target and caller namespace relationships and may fail for unmappable PIDs. Some enum values are hidden behind `__KERNEL__`; userspace must not rely on those. `LISTNS_CURRENT_USER` is a sentinel all-ones value and must not be confused with a real namespace ID.

## Test/Build Signals
Build signals include clean compilation against `<linux/nsfs.h>` and correct ioctl numbers. Runtime tests should open namespace fds, query `NS_GET_NSTYPE`, validate owner/parent behavior where applicable, and verify mount namespace info version sizes such as `MNT_NS_INFO_SIZE_VER0`.

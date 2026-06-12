# Research: sources/linux/tools/include/uapi/linux/nsfs.h

## Purpose
This header defines the user-space ABI for namespace filesystem (`nsfs`) ioctls and namespace identifier records used by tools that inspect, translate, or enumerate Linux namespaces.

## Important APIs/Data Structures
Key ioctl commands include `NS_GET_USERNS`, `NS_GET_PARENT`, `NS_GET_NSTYPE`, `NS_GET_OWNER_UID`, pid/tgid translation commands, mount namespace walk commands, and generic namespace ID retrieval via `NS_GET_ID`. `struct mnt_ns_info` reports mount namespace size, mount count, and namespace ID. `struct nsfs_file_handle` provides a stable namespace file handle. `struct ns_id_req` carries request size, namespace ID, namespace type filter, and owning user namespace ID for `statns(2)` and `listns(2)` style APIs.

## Control Flow
There is no executable control flow. Runtime flow is driven by user tools opening namespace file descriptors and issuing the defined ioctls, with structure `size` fields allowing the kernel to distinguish ABI versions.

## Dependencies
The file depends on `<linux/ioctl.h>` for `_IO` and `_IOR` command construction and `<linux/types.h>` for fixed-width UAPI integer types.

## Integration Points
It integrates with procfs namespace links, `setns`/namespace inspection tooling, mount namespace enumeration, and any user-space code that maps namespace IDs back to namespace types or initial namespace constants.

## Risks
The ABI is size-sensitive: changing struct layouts or enum values would break userspace. The `__KERNEL__`-guarded constants must not leak into ordinary userspace assumptions. Namespace ID and inode constants are stable identifiers, not allocation policies.

## Test/Build Signals
Build validation is primarily header compilation through tools that include Linux UAPI headers. Runtime validation requires issuing ioctls against real namespace file descriptors and checking expected `ENOTTY`/permission behavior on unsupported kernels.

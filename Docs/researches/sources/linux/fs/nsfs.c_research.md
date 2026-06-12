# Research: sources/linux/fs/nsfs.c

## Purpose
`nsfs.c` implements the namespace pseudo-filesystem used for namespace file descriptors, namespace paths, namespace ioctls, file-handle export support, and active namespace reference management.

## Important APIs/Data Structures
Important APIs include `nsfs_get_root()`, `ns_get_path_cb()`, `ns_get_path()`, `open_namespace_file()`, `open_namespace()`, `open_related_ns()`, `ns_ioctl()`, `ns_get_name()`, `proc_ns_file()`, `ns_match()`, `is_current_namespace()`, `nsfs_init()`, `nsproxy_ns_active_get()`, and `nsproxy_ns_active_put()`. Key data includes `nsfs_mnt`, `nsfs_root_path`, `struct ns_common`, `proc_ns_operations`, stashed dentries, `struct mnt_ns_info`, and `struct nsfs_file_handle`.

## Control Flow
Namespace references are converted into stable nsfs paths through `path_from_stashed()`. Opening a namespace consumes a namespace reference and returns either a file or fd. `ns_ioctl()` validates supported commands, enforces permission for sequential mount namespace traversal, then handles owner/user/parent/type/id/pid translations and extensible mount namespace info ioctls. Exportfs support encodes namespace ids into file handles and decodes them back through the namespace tree with permission checks.

## Dependencies
The file depends on pseudo filesystem infrastructure, proc namespace operations, mount namespace internals, pid/user/ipc/time/uts/net/cgroup namespace headers, exportfs, stashed dentry helpers, file descriptor helpers, RCU, and permission helpers such as `may_see_all_namespaces()`.

## Integration Points
Proc namespace files and namespace-related syscalls/ioctls use this filesystem to expose namespace handles. `open_related_ns()` is exported for other kernel code. Exportfs operations allow namespace file handles to be encoded and reopened. Mount namespace traversal integrates with namespace tree helpers.

## Risks
Namespace lifetime is subtle: active references, passive references, stashed dentries, and resurrection of namespace subtrees must remain balanced. Ioctl permission checks guard cross-namespace visibility. File-handle decode is intentionally racy around active state but must still avoid exposing unauthorized namespaces. Extensible ioctl sizes must remain backward/forward compatible.

## Test/Build Signals
Runtime tests should cover `/proc/<pid>/ns/*` open/readlink behavior, namespace ioctls, parent/user namespace retrieval, pid translation ioctls, mount namespace info/next/prev ioctls, file-handle encode/open, and permission denial without namespace visibility rights. Build signals include successful compilation across namespace feature config combinations.

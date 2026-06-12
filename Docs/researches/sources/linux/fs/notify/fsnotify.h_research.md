# Research: sources/linux/fs/notify/fsnotify.h

## Purpose
`fsnotify.h` is the private core fsnotify header for connector access, object-to-superblock helpers, mark cleanup helpers, and shared declarations used by notify implementation files.

## Important APIs/Data Structures
It defines `fsnotify_connp_t` as an RCU pointer to `struct fsnotify_mark_connector` and inline accessors for connector objects: inode, mount, superblock, and mount namespace. It declares `fsnotify_mark_srcu`, `fsnotify_compare_groups()`, `fsnotify_flush_notify()`, `fsnotify_unmount_inodes()`, `fsnotify_destroy_marks()`, `fsnotify_set_children_dentry_flags()`, and `fsnotify_init_connector_caches()`.

## Control Flow
The header contributes inline cleanup wrappers such as `fsnotify_clear_marks_by_inode()`, `fsnotify_clear_marks_by_mount()`, `fsnotify_clear_marks_by_sb()`, and `fsnotify_clear_marks_by_mntns()`, each forwarding to `fsnotify_destroy_marks()` with the correct connector pointer.

## Dependencies
It depends on core fsnotify definitions, list/SRCU/types headers, and mount internals. It assumes objects embed connector pointers in inode, real mount, superblock fsnotify info, or mount namespace.

## Integration Points
`fsnotify.c`, `mark.c`, `fdinfo.c`, fanotify, and inotify include this header to coordinate mark connector handling. Superblock teardown and object eviction use its cleanup wrappers.

## Risks
Connector type accessors trust `conn->type`; misuse with a mismatched object type can corrupt state or read invalid memory. Cleanup wrappers must only be called when the associated object lifetime is valid enough to dereference its connector pointer.

## Test/Build Signals
Build coverage comes from all fsnotify users because this header is included across the subsystem. Runtime signals include successful mark add/remove on all object types and clean teardown of watched inodes, mounts, superblocks, and mount namespaces.

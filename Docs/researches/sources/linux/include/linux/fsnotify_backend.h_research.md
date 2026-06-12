# Research: sources/linux/include/linux/fsnotify_backend.h

## Purpose
This header defines the backend-facing contract for Linux filesystem notifications. It centralizes event masks, group operations, mark iteration helpers, and typed accessors that let inotify, fanotify, dnotify, and mount-namespace notification code consume VFS events without knowing the original event object shape.

## Important APIs/Data Structures
Important masks include `FS_ACCESS`, `FS_MODIFY`, `FS_OPEN_PERM`, `FS_PRE_ACCESS`, mount events, child-event flags, and aggregate masks such as `ALL_FSNOTIFY_EVENTS`. `struct fsnotify_ops` is the backend callback table. `struct fsnotify_group` owns queue state, priority, marks, memcg/user namespace accounting, and inotify/fanotify private unions. Event payload types are described by `enum fsnotify_data_type`, `struct file_range`, `struct fs_error_report`, and `struct fsnotify_mnt`. `struct fsnotify_iter_info` tracks matching marks across inode, mount, superblock, parent, second inode, and namespace iterator slots.

## Control Flow
VFS call sites pass a mask plus typed data into fsnotify core code. The core resolves interested marks, fills `fsnotify_iter_info`, orders groups by `enum fsnotify_group_prio`, and invokes `handle_event` or `handle_inode_event`. Queue overflow and permission-response state are carried in `struct fsnotify_group`.

## Dependencies
The header depends on VFS types, paths, dentries, idr, spinlocks, mutexes, wait queues, mempools, memcg, user namespaces, refcounts, and `memalloc_nofs_save()` scope handling.

## Integration Points
It is the integration surface between the VFS, filesystem error reporting, mount namespace events, and notification backends. Backend implementations must provide lifecycle hooks and respect mark-locking helpers.

## Risks
Bit masks are ABI-adjacent and intentionally align with inotify constants; changing them risks userspace-visible regressions. Locking must keep `mark_mutex` under NOFS context to avoid reclaim recursion. Data accessor helpers return `NULL` for mismatched payload types, so callers must branch carefully.

## Test/Build Signals
Build coverage depends on `CONFIG_INOTIFY_USER`, `CONFIG_FANOTIFY`, and fsnotify users. Useful signals are successful VFS/inotify/fanotify builds, lockdep coverage around mark locking, and event tests for rename, overflow, permission, and mount events.

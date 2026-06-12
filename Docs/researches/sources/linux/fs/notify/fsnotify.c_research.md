# Research: sources/linux/fs/notify/fsnotify.c

## Purpose
`fsnotify.c` is the central event dispatch engine for Linux fsnotify. It receives VFS event hooks, determines which inode/parent/mount/superblock/mount-namespace marks are interested, orders delivery by group priority, and calls backend handlers.

## Important APIs/Data Structures
Important entry points include `fsnotify()`, `__fsnotify_parent()`, `fsnotify_pre_content()`, `fsnotify_open_perm_and_set_mode()`, `fsnotify_mnt()`, deletion hooks for inode/vfsmount/mntns/superblock objects, and `fsnotify_set_children_dentry_flags()`. Dispatch uses `struct fsnotify_iter_info`, mark connectors, object masks, mark ignore masks, and backend `struct fsnotify_ops`.

## Control Flow
Fast paths first check aggregate masks and connector presence to avoid taking SRCU when no watcher can match. Parent-aware events resolve whether parent/name information is needed, snapshot dentries when required, and invoke `fsnotify()`. The main dispatch initializes mark iterators from watched objects, merges sorted mark lists by group priority, computes per-group report masks, applies ignore masks, and calls either backend `handle_event` or the generic inode handler. Permission events can short-circuit on nonzero backend responses.

## Dependencies
The file depends on dcache/inode/superblock/mount state, fsnotify backend definitions, SRCU-protected mark lists, mount internals, page-aligned range reporting, and fanotify permission configuration. It calls into `mark.c` for mark cleanup and iteration, and into backend ops supplied by inotify/fanotify/dnotify-style users.

## Integration Points
VFS hooks call this file through fsnotify helpers. Object teardown calls clear marks by inode, mount, mount namespace, and superblock. Fanotify permission optimization integrates through `fsnotify_open_perm_and_set_mode()`, and mount namespace fanotify uses `fsnotify_mnt()`.

## Risks
The dispatch ordering and ignore-mask merging are subtle; delivering marks from the same group separately can produce duplicate or incorrectly ignored events. Parent/name handling can leak unexpected names or miss child events if dentry flags are stale. Permission events run in sensitive open/read/write paths, so incorrect filtering can cause deadlocks, missed access control, or performance regressions.

## Test/Build Signals
Build checks include `BUILD_BUG_ON(HWEIGHT32(ALL_FSNOTIFY_BITS) != 26)` and config-gated permission support. Runtime tests should cover inode, parent-child, mount, sb, and mntns marks; rename cookies; ignore masks; unmount cleanup; parent dentry flag updates; fanotify permission/pre-content decisions; and no-event fast paths.

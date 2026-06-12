# Research: sources/linux/fs/notify/fdinfo.c

## Purpose
`fdinfo.c` emits inotify and fanotify mark details into `/proc/<pid>/fdinfo/<fd>` when procfs support is enabled. It gives userspace observability into watched objects, masks, ignored masks, and file handles.

## Important APIs/Data Structures
The central helper is `show_fdinfo()`, which walks `group->marks_list` under `group->mark_mutex`. Inotify output uses `struct inotify_inode_mark`, `inotify_mark_user_mask()`, and inode metadata. Fanotify output uses `fanotify_mark_user_flags()`, connector object types, inode/mount/superblock/mount-namespace identifiers, and mark masks.

## Control Flow
For each fdinfo request, the file operation calls `inotify_show_fdinfo()` or `fanotify_show_fdinfo()`. The generic walker invokes a format callback for each mark until the seq file overflows. For inode marks, `show_mark_fhandle()` optionally encodes an exportfs file handle if `CONFIG_EXPORTFS` is available.

## Dependencies
The file depends on procfs seq files, fsnotify groups and connectors, inotify and fanotify private headers, exportfs, inode references via `igrab()/iput()`, and mount internals. Most definitions are compiled only under `CONFIG_PROC_FS`, `CONFIG_INOTIFY_USER`, `CONFIG_FANOTIFY`, and optionally `CONFIG_EXPORTFS`.

## Integration Points
`inotify_user.c` and `fanotify_user.c` install these callbacks through their `file_operations.show_fdinfo` fields. The code reads mark state produced by `mark.c` and fanotify/inotify front ends but does not modify marks.

## Risks
Fdinfo walks live mark lists; missing group locking or inode reference acquisition would race with mark deletion. Exportfs handle generation may fail or be unavailable and must remain optional. Output format is user-visible, so field names and ordering should not change casually.

## Test/Build Signals
Build coverage is controlled by procfs, inotify, fanotify, and exportfs config combinations. Runtime signals include readable fdinfo for active inotify/fanotify descriptors, correct inode/mount/sb/mntns rows, graceful seq overflow handling, and no crashes while marks are concurrently removed.

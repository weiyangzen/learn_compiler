# Research: sources/linux/include/linux/fsnotify.h

## Purpose
`fsnotify.h` provides inline VFS hooks for emitting filesystem notification events to fanotify/inotify/dnotify backends while avoiding duplicated call patterns.

## Important APIs/Data Structures
Watcher checks use `fsnotify_sb_has_priority_watchers()` and `fsnotify_sb_has_watchers()`. Event emitters include `fsnotify_name()`, `fsnotify_dirent()`, `fsnotify_inode()`, `fsnotify_parent()`, `fsnotify_dentry()`, `fsnotify_path()`, and `fsnotify_file()`. Permission hooks cover open/access/mmap/truncate when fanotify permission support is enabled. Operation-specific helpers report link count, move, inode/mount/mntns deletion, create/link/delete/unlink/mkdir/rmdir, access/modify/open/close, xattr/change, and mount attach/detach/move.

## Control Flow
VFS and filesystem code call the operation helper after or before an operation. The helper checks superblock watcher state, composes masks such as `FS_ISDIR`, may audit child events, then calls backend functions like `fsnotify()` or `__fsnotify_parent()`.

## Dependencies
It includes fsnotify backend, audit, slab, and bug headers, and depends on VFS inode/dentry/file/path types and event masks.

## Integration Points
VFS operations, audit, fanotify permission/HSM pre-content events, inotify/dnotify backends, mount namespace events, and superblock fsnotify state integrate here.

## Risks
Event ordering and stable dentry names are important; comments call out caller responsibility. Permission hooks must not run under sb freeze protection. Some events must pass inode data even if dentries become negative.

## Test/Build Signals
Inotify/fanotify tests, rename cookie pairing, permission-event denial, HSM pre-content events, mount attach/detach notifications, and builds with/without `CONFIG_FANOTIFY_ACCESS_PERMISSIONS` validate behavior.

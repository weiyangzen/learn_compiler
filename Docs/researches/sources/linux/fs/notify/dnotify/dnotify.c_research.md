# Research: sources/linux/fs/notify/dnotify/dnotify.c

## Purpose
This file implements legacy dnotify on top of fsnotify. It lets processes attach directory watches to file descriptors with `fcntl`, receive `SIGIO` notifications, and optionally remove one-shot watches after the first matching event.

## Important APIs/Data Structures
Important globals are `dir_notify_enable`, `dnotify_struct_cache`, `dnotify_mark_cache`, and `dnotify_group`. `struct dnotify_mark` embeds `struct fsnotify_mark` and chains `struct dnotify_struct` entries. Main functions include `dnotify_recalc_inode_mask`, `dnotify_handle_event`, `dnotify_flush`, `convert_arg`, `attach_dn`, `fcntl_dirnotify`, and `dnotify_init`. `dnotify_fsnotify_ops` supplies `.handle_inode_event` and `.free_mark`.

## Control Flow
`dnotify_init` creates caches, allocates an fsnotify group, and registers a sysctl when available. `fcntl_dirnotify` validates enablement and directory input, converts `DN_*` flags to `FS_*` masks, passes the request through `security_path_notify`, allocates mark/list state, locks the group, attaches or updates a watch, and handles the close-vs-fcntl race with `fget_raw`. `dnotify_handle_event` scans the mark's watcher list, sends `send_sigio`, and removes non-multishot entries. `dnotify_flush` removes a matching watch on file close and detaches the mark when the last watcher disappears.

## Dependencies
The file depends on fsnotify backend APIs, `linux/dnotify.h`, file ownership/signal APIs, LSM `security_path_notify`, slab caches, spinlocks, optional sysctl registration, and directory inode checks.

## Integration Points
The fsnotify core calls `dnotify_handle_event` for inode events matching dnotify marks. VFS close paths call `dnotify_flush`, and fcntl directory-notify setup calls `fcntl_dirnotify`. User-visible behavior depends on `F_SETOWN`/`SIGIO` ownership state and the `/proc/sys/fs/dir-notify-enable` sysctl when enabled.

## Risks
Concurrency is the main risk: close races, group locking, mark reference lifetimes, and list updates under `fsn_mark->lock` must stay aligned. One-shot removal recalculates masks while iterating. `dir_notify_enable` can reject setup globally. Signal delivery only identifies the fd and poll code, so user space must disambiguate events.

## Test/Build Signals
Build should include `dnotify.o` with `CONFIG_DNOTIFY` and fsnotify core. Runtime tests should cover adding/removing watches, multishot vs one-shot behavior, close cleanup, sysctl disablement, non-directory `-ENOTDIR`, LSM denial, concurrent close during setup, and signal delivery for create/delete/modify/rename events.

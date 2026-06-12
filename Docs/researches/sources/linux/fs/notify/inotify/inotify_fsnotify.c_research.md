# Research: sources/linux/fs/notify/inotify/inotify_fsnotify.c

## Purpose
`inotify_fsnotify.c` adapts fsnotify core inode events into inotify-specific queued events and provides the inotify `fsnotify_ops` backend.

## Important APIs/Data Structures
The main entry point is `inotify_handle_inode_event()`. Supporting functions include `event_compare()`, `inotify_merge()`, `inotify_freeing_mark()`, `inotify_free_group_priv()`, `inotify_free_event()`, and `inotify_free_mark()`. It operates on `struct inotify_event_info`, `struct inotify_inode_mark`, the group's IDR data, and the shared fsnotify queue.

## Control Flow
When fsnotify dispatches an inode event to an inotify mark, the handler validates the watch descriptor, allocates an inotify event in the listener's memcg, copies the optional name, maps the cookie, queues the event with merge support, and destroys one-shot marks after delivery. During mark freeing, it queues `IN_IGNORED`, removes the watch descriptor from the IDR, and decrements watch accounting.

## Dependencies
The file depends on dcache/path/inode types, fsnotify queue APIs, inotify private structures, memcg switching, scheduler/user memory context helpers, IDR cleanup from `inotify_user.c`, and the slab cache declared there.

## Integration Points
`inotify_user.c` installs `inotify_fsnotify_ops` into new fsnotify groups. Core dispatch in `fsnotify.c` calls `handle_inode_event`. Queueing goes through `fsnotify_add_event()`, and release/destroy paths use the backend free callbacks.

## Risks
Event merging must not merge `IN_IGNORED` and must compare all user-visible event identity fields. Watch descriptors can be invalidated concurrently, so reporting with `wd == -1` must be avoided. Allocation failure is converted to queue overflow; changing that behavior can break userspace loss detection.

## Test/Build Signals
Runtime tests should cover duplicate event merging, named child events, rename cookies, one-shot removal, queue overflow on allocation failure or max queue length, and `IN_IGNORED` generation. Build signals include successful registration of all `fsnotify_ops` callbacks.

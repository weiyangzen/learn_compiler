# Research: sources/linux/fs/notify/notification.c

## Purpose
`notification.c` implements the generic fsnotify notification queue used by groups such as inotify and fanotify. It handles event insertion, overflow events, event merging hooks, wakeups, removal, destruction, and queue flushing.

## Important APIs/Data Structures
Key functions are `fsnotify_get_cookie()`, `fsnotify_insert_event()`, `fsnotify_remove_queued_event()`, `fsnotify_peek_first_event()`, `fsnotify_remove_first_event()`, `fsnotify_flush_notify()`, and `fsnotify_destroy_event()`. The central data is `group->notification_list`, `notification_lock`, `q_len`, `max_events`, `overflow_event`, and backend `free_event`.

## Control Flow
Backends allocate a concrete event and call the queue insertion path with optional merge and insert callbacks. The queue rejects events for shutdown groups, substitutes a per-group overflow event when full, merges when requested, appends events, wakes readers, and sends async SIGIO. Readers peek/remove events and later destroy them through the backend callback.

## Dependencies
It depends on fsnotify backend types, list/spinlock/wait/fasync primitives, atomic cookie generation, and backend event-free callbacks.

## Integration Points
Inotify uses merge callbacks for identical adjacent events. Fanotify uses insertion hooks for merge hashes and custom read-side removal. Group destruction calls `fsnotify_flush_notify()`, and VFS rename notification uses `fsnotify_get_cookie()` to correlate paired move events.

## Risks
Overflow event handling relies on one persistent per-group event and must not queue it more than once. Queue length must remain balanced on every add/remove path. Destroying a still-queued event is a bug; permission events can be removed and freed on different CPUs, so locking checks matter.

## Test/Build Signals
Runtime coverage should include queue full behavior, overflow event single-queueing, event merging, blocking/nonblocking reads waking on insert, async notification, group shutdown rejection, and close-time queue flush. Rename tests should observe paired cookies.

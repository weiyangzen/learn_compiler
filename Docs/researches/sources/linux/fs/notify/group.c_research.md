# Research: sources/linux/fs/notify/group.c

## Purpose
`group.c` manages fsnotify group allocation, reference counting, shutdown, event-queue flushing, mark cleanup, and async notification setup. A group represents one watcher instance such as an inotify or fanotify fd.

## Important APIs/Data Structures
Public functions include `fsnotify_alloc_group()`, `fsnotify_destroy_group()`, `fsnotify_group_stop_queueing()`, `fsnotify_get_group()`, `fsnotify_put_group()`, and `fsnotify_fasync()`. The key object is `struct fsnotify_group`, including `refcnt`, `notification_lock`, `notification_list`, `notification_waitq`, `mark_mutex`, `marks_list`, `ops`, `overflow_event`, and backend private data.

## Control Flow
Allocation initializes locks, wait queues, mark lists, queue limits, ops, flags, and a starting reference. Destruction stops new queueing, clears all marks, waits for user-wait pins, waits for deferred mark destruction, flushes queued events, frees the overflow event, and drops the final group reference. Final free calls backend private cleanup before releasing memcg and mutex resources.

## Dependencies
The file depends on fsnotify backend types, mark cleanup from `mark.c`, queue flushing from `notification.c`, wait queues, fasync helpers, memcg references, and backend `fsnotify_ops`.

## Integration Points
Inotify and fanotify allocate one group per userspace fd and destroy the group from their release paths. Mark lifetime code holds group references from marks, and notification queue code wakes group wait queues for readers.

## Risks
Shutdown ordering is critical: queueing must stop before marks and events are drained, and user-wait pins must be released before final free. A backend that forgets to free private data or overflow events can leak memory. Incorrect refcounting between marks and groups can produce use-after-free during concurrent event delivery.

## Test/Build Signals
Test signals include clean close of inotify/fanotify fds with active marks, pending events, overflow events, and permission events. Async notification behavior can be checked through `F_SETFL/O_ASYNC` users. Build signals come from backend ops requiring `free_group_priv`, `free_event`, and `free_mark` implementations.

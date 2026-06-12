# Research: sources/linux/drivers/media/v4l2-core/v4l2-event.c

## Purpose
This file implements the V4L2 event subscription, queuing, dequeueing, and wakeup mechanisms used by video-device and sub-device file handles. It provides per-file-handle event queues, bounded subscription storage, replacement/merge behavior for overflow, and source-change subscription helpers.

## Important APIs/data structures
- `struct v4l2_fh` carries the file-handle event state: `available`, `subscribed`, `navailable`, `sequence`, `wait`, and `subscribe_lock`.
- `struct v4l2_subscribed_event` owns a ring of `struct v4l2_kevent` objects for one `(type, id)` subscription.
- `v4l2_event_dequeue()` returns queued events, optionally blocking until one is available.
- `v4l2_event_queue()` broadcasts an event to all subscribed file handles of a video device.
- `v4l2_event_queue_fh()` queues to one file handle.
- `v4l2_event_subscribe()`, `v4l2_event_unsubscribe()`, and `v4l2_event_unsubscribe_all()` manage subscription lifetime.
- `v4l2_src_change_event_subscribe()` and `v4l2_src_change_event_subdev_subscribe()` install source-change merge/replace behavior.

## Control flow
Queueing begins with `v4l2_event_queue()` or `v4l2_event_queue_fh()`, which captures a shared nanosecond timestamp and takes `vdev->fh_lock`. `__v4l2_event_queue_fh()` looks up the matching subscription by event type and id. If the subscription ring is full, it removes the oldest queued event, decrements queue counters, and either asks subscription ops to replace a single-slot event or merge the oldest dropped payload into the next-oldest payload. It then writes the new event data, sequence number, id, and timestamp into the next ring slot, appends it to `fh->available`, increments counters, and wakes waiters.

Dequeueing takes `vdev->fh_lock`, pops the first available event, writes pending count and timestamp into userspace-visible form, advances the subscription ring head, and decrements in-use state. Blocking dequeue temporarily releases `vdev->lock` before waiting on `fh->wait`, then reacquires it after an event is dequeued or the wait is interrupted.

Subscription creation allocates a flex-array `struct v4l2_subscribed_event`, initializes its event slots, then serializes list insertion with `subscribe_lock` plus `fh_lock`. Duplicate subscriptions are silently treated as already listening. Unsubscribe removes queued events for the subscription, optionally calls `ops->del()`, and frees the subscription after releasing locks.

## Dependencies
The file depends on V4L2 file handles, V4L2 video devices, wait queues, spinlocks, ktime, flex-array allocation, and optional subscription callbacks from event producers. It is tightly coupled to `v4l2-fh.c`, which initializes the file-handle lists, wait queue, and subscription mutex.

## Integration points
`v4l2-ioctl.c` reaches these helpers through `VIDIOC_DQEVENT`, `VIDIOC_SUBSCRIBE_EVENT`, and `VIDIOC_UNSUBSCRIBE_EVENT` wrappers. Drivers and subdevs queue events when source state, controls, or hardware status changes. Source-change events use the provided merge/replace ops so multiple changes are accumulated instead of silently discarded.

## Risks
Correct lock ordering matters: subscription changes combine `subscribe_lock` and `vdev->fh_lock`, while queue/dequeue operations use the spinlock. Overflow behavior depends on event-specific `replace` and `merge` callbacks; missing callbacks can lose old payload detail when ring depth is too small. Blocking dequeue deliberately drops the video-device mutex while waiting, so callers must tolerate state changes before the lock is reacquired.

## Test/build signals
Tests should cover duplicate subscription, unsubscribe with pending events, queue overflow with one and multiple slots, blocking and nonblocking dequeue, wake-all behavior during teardown, and source-change bit merging. Build signals are ordinary V4L2 core dependencies plus the exported GPL symbols used by ioctl and subdev code.

# Research: sources/linux/include/media/v4l2-event.h

## Purpose
`v4l2-event.h` defines the V4L2 event subscription and delivery framework. It lets drivers and the core queue events to individual file handles or all handles on a video device, subscribe/unsubscribe event types, merge or replace queued events, and wake listeners during unregister.

## Important APIs/Data Structures
`struct v4l2_kevent` wraps a userspace `struct v4l2_event` with list linkage, parent subscription pointer, and timestamp. `struct v4l2_subscribed_event_ops` provides optional `add`, `del`, `replace`, and `merge` callbacks. `struct v4l2_subscribed_event` records event type, ID, flags, owning `v4l2_fh`, optional object node, ops, ring-buffer size, first index, in-use count, and a counted flexible array of queued events.

Public APIs include `v4l2_event_dequeue()`, `v4l2_event_queue()`, `v4l2_event_queue_fh()`, `v4l2_event_wake_all()`, `v4l2_event_pending()`, `v4l2_event_subscribe()`, `v4l2_event_unsubscribe()`, `v4l2_event_unsubscribe_all()`, subdevice unsubscribe, and source-change subscription helpers.

## Control Flow
File handles subscribe to event types, creating per-file-handle subscription objects and event rings. Drivers queue events either to all file handles of a `video_device` or to one `v4l2_fh`. If an event queue is full, subscription ops can replace or merge events. Userspace dequeues events via the file handle; blocking behavior depends on the nonblocking flag. Unregister wakes all file handles so waits can terminate.

## Dependencies
The header uses Linux types and wait queues plus `linux/videodev2.h`. It forward-declares `v4l2_fh`, `v4l2_subdev`, and `video_device`.

## Integration Points
It depends on `v4l2-fh.h` because event lists and wait queues live in `struct v4l2_fh`. Control events integrate through `v4l2-ctrls.h` subscription operations. Ioctl integration is via `VIDIOC_SUBSCRIBE_EVENT`, `VIDIOC_UNSUBSCRIBE_EVENT`, and `VIDIOC_DQEVENT` paths declared in `v4l2-ioctl.h`.

## Risks
Drivers should only fill event type and data fields before queuing; the framework owns the remaining metadata. Queue sizing affects loss/merge behavior. Subscription callbacks must remain ordered under the file-handle subscribe lock. Forgetting `v4l2_event_unsubscribe_all()` during file-handle cleanup can leak subscriptions.

## Test/Build Signals
Runtime signals include correct pending-event counts, wakeups on queue and unregister, expected merge/replace behavior for bounded queues, source-change helper accepting only source-change events, and clean unsubscribe-all behavior during `v4l2_fh_exit()`.

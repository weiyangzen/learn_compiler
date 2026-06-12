# Research: sources/linux/drivers/media/mc/mc-request.c

## Purpose
This file implements media request objects, the anonymous request file descriptor ABI, request queue/reinit ioctls, request polling, and binding/completion helpers for objects such as controls and buffers.

## Important APIs/Data Structures
- `struct media_request` is managed with a `kref`, request state, object list, spinlock, poll waitqueue, incomplete-object count, and manual-completion flag.
- `request_fops` backs anonymous request files with poll, ioctl, compat ioctl, and release.
- Public APIs include `media_request_alloc()`, `media_request_get_by_fd()`, `media_request_put()`, `media_request_object_bind()`, `media_request_object_unbind()`, `media_request_object_complete()`, and `media_request_manual_complete()`.
- Request states are converted to debug strings by `media_request_state_str()`.

## Control Flow
`MEDIA_IOC_REQUEST_ALLOC` creates a request and publishes an anonymous fd. Queue ioctl serializes on `mdev->req_queue_mutex`, transitions idle requests to validating, calls driver `req_validate`, sets queued state on success, invokes driver `req_queue`, and holds a request reference until completion. Reinit only works in idle or complete state with no active access, switches to cleaning, unbinds and puts objects, and returns to idle. Objects are bound while updating or queued, incrementing incomplete count; completion or unbind decrements it and completes the request when no incomplete objects remain unless manual completion is active.

## Dependencies
- Media device ops `req_validate`, `req_queue`, and optional `req_alloc`/`req_free`.
- Linux anonymous inode, fd helpers, kref, spinlock, mutex, waitqueue, poll, and compat ioctl support.
- Object-specific `media_request_object_ops`, especially mandatory `release` and optional `unbind`.

## Integration Points
- Media-device ioctl handling in `mc-device.c` calls `media_request_alloc()`.
- V4L2 controls/buffers and driver-specific request users bind objects into a request and signal completion through this file.
- Userspace observes request completion through `EPOLLPRI` and can reuse a request with `MEDIA_REQUEST_IOC_REINIT`.

## Risks
- State transitions are subtle: validation, queueing, cleaning, updating, and completion are protected by both request spinlock and device queue mutex.
- Completion holds a request reference from queue time; missing object completion or manual completion leaves requests queued.
- `media_request_get_by_fd()` must reject fds from other media devices to avoid cross-device request misuse.
- Object release warns if still bound, so drivers must unbind in all cancellation/error paths.

## Test/Build Signals
- Build with media request support through the media-controller core.
- ABI tests should allocate, queue, poll for completion, reinit, close, and attempt invalid queue/reinit state transitions.
- Driver tests should cover validation failure, immediate object completion during queueing, manual completion, object unbind before completion, and cross-device fd rejection.

# Research: sources/linux/include/media/media-request.h

## Purpose
Defines Media Controller request state, request objects, locking helpers, lifecycle APIs, and object binding/completion operations.

## Important APIs/Data Structures
- enum media_request_state enumerates idle, validating, queued, complete, cleaning, and updating states.
- struct media_request stores media_device, kref, debug string, state, update/access counters, object list, incomplete count, manual completion flag, poll waitqueue, and spinlock.
- media_request_lock_for_access/update helpers gate completed-request access and idle/updating mutation.
- media_request_get/put/get_by_fd/alloc manage request references and fds.
- media_request_mark_manual_completion() and media_request_manual_complete() support delayed completion.
- struct media_request_object_ops and struct media_request_object define per-object prepare/unprepare/queue/unbind/release behavior and binding state.

## Control Flow
Users allocate a request fd, drivers bind request objects while the request is idle/updating, validation and queueing move state under media-device request locks, object completion decrements incomplete counts, and the request completes when all objects finish or manual completion is invoked.

## Dependencies
- linux list/slab/spinlock/refcount
- media/media-device.h
- CONFIG_MEDIA_CONTROLLER gates real APIs versus stubs.

## Integration Points
- Used by V4L2 request API users to tie controls, buffers, and driver-private objects into atomic per-frame work.
- media_device_ops in media-device.h supplies request allocation/free/validate/queue hooks.

## Risks
- State transitions are strict; update/access locks return -EBUSY or -EINVAL depending on config/state.
- Every bound object must eventually be unbound or completed or the request never completes.
- Buffer objects are queued last by bind ordering, and drivers must preserve that dependency.
- Disabled media controller builds provide stubs that can silently do nothing.

## Test/Build Signals
Build with requests enabled and disabled. Runtime tests should cover request fd lookup, update locking, validation failure, queue ordering, object completion, manual completion, poll wakeup, and release cleanup.

# Research: sources/linux/drivers/media/v4l2-core/v4l2-ctrls-request.c

## Purpose

This file integrates V4L2 controls with the Media Request API. It creates request-scoped control handlers, binds them to media requests, stores per-request control values, retrieves completed request values, applies queued request values to live controls, and completes request objects by snapshotting current or volatile control state.

## Important APIs/Data Structures

- `v4l2_ctrl_handler_init_request()` and `v4l2_ctrl_handler_free_request()` initialize and clean request-related handler fields.
- `v4l2_ctrl_request_hdl_find()` finds a request-scoped handler for a parent handler while a request is validating or queued.
- `v4l2_ctrl_request_hdl_ctrl_find()` returns a control only if that control has a valid request value.
- `v4l2_g_ext_ctrls_request()` implements `G_EXT_CTRLS` for `V4L2_CTRL_WHICH_REQUEST_VAL`.
- `try_set_ext_ctrls_request()` implements request-aware try/set extended controls.
- `v4l2_ctrl_request_setup()` applies queued request values to the main live controls.
- `v4l2_ctrl_request_complete()` snapshots final control state into the request object and marks it complete.
- `req_ops` provides Media Request object callbacks for queue, unbind, and release.

## Control Flow

Request setup starts lazily. When userspace sets controls against a request fd, `try_set_ext_ctrls_request()` obtains the request, locks it for update, finds or creates a request object with `v4l2_ctrls_find_req_obj()`, then calls the common extended-control set/try implementation on the request-scoped handler. Creating a request handler clones refs from the main handler, skipping refs imported from other devices, and binds the new handler as a `media_request_object`.

Getting controls from a request requires a completed request. `v4l2_g_ext_ctrls_request()` obtains the request by fd, verifies `MEDIA_REQUEST_STATE_COMPLETE`, locks for access, finds the request object, then delegates to `v4l2_g_ext_ctrls_common()` with the request handler.

Queueing a request calls `v4l2_ctrl_request_queue()`, which links the handler into the parent handler's queued-request list. Applying a queued request with `v4l2_ctrl_request_setup()` finds request values per cluster, copies request values to `p_new`, handles volatile autocluster auto-to-manual transitions, and invokes `try_or_set_cluster()` to update live controls.

Completing a request snapshots values. `v4l2_ctrl_request_complete()` creates an empty request handler if necessary, refreshes volatile controls through `g_volatile_ctrl`, copies request or current values into per-request storage, removes the queued marker, completes the media request object, and drops its reference.

## Dependencies

The file depends on the Media Request API (`media_request_object_*`, request states, update/access locks), V4L2 control core helpers from `v4l2-ctrls-priv.h`, and V4L2 device/ioctl definitions. It uses handler locks from the parent control handler and request locks from the media device/request layer.

## Integration Points

- `v4l2-ctrls-api.c` dispatches request-valued get/try/set operations here.
- `v4l2-ctrls-core.c` supplies handler cloning, request/current/new value copy helpers, cluster setting, and volatile update helpers.
- `v4l2-dev.c` serializes file release with request queueing when the device supports requests, preventing request queue/release races.
- Drivers that support requests call `v4l2_ctrl_request_setup()` before processing a request and `v4l2_ctrl_request_complete()` when request processing finishes.

## Risks

Request object lifetime is subtle: request handlers are dynamically allocated, bound, referenced, queued, completed, unbound, and released through Media Request callbacks. Missing a `media_request_object_put()` or list removal would leak objects or leave stale queued entries. The code distinguishes update locks from access locks and request states; accepting the wrong state can let userspace mutate completed/queued controls or read incomplete values. Volatile controls must be snapshotted at completion time, not later, or completed request reads become nondeterministic. Memory allocation failures when creating empty completion handlers can leave completed requests without control state and later reads return `-ENOMEM`.

## Test/Build Signals

Build with `CONFIG_MEDIA_CONTROLLER`/request-capable media drivers enabled. Runtime tests should cover setting request controls, trying request controls, reading completed request values, applying queued controls to hardware, completing requests with and without explicitly set controls, volatile control snapshotting, request cancellation/unbind paths, and concurrent release versus request queueing. Negative tests should cover invalid request fds, missing media device, wrong request states, completed-object reuse, and allocation failures where possible.

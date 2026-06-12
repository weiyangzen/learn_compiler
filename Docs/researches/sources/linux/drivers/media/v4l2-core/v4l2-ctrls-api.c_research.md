# Research: sources/linux/drivers/media/v4l2-core/v4l2-ctrls-api.c

## Purpose

This file implements the V4L2 controls framework uAPI operations. It handles `VIDIOC_G_EXT_CTRLS`, `VIDIOC_TRY_EXT_CTRLS`, `VIDIOC_S_EXT_CTRLS`, legacy single-control get/set ioctls, control query/menu ioctls, control event subscription, and control poll support. It bridges userspace structures to the internal control core implemented in `v4l2-ctrls-core.c`.

## Important APIs/Data Structures

- `struct v4l2_ctrl_helper` records the requested control reference, cluster master reference, and next request index within the same cluster.
- `v4l2_g_ext_ctrls()`, `v4l2_try_ext_ctrls()`, and `v4l2_s_ext_ctrls()` are exported extended-control uAPI entry points.
- `v4l2_g_ext_ctrls_common()` and `try_set_ext_ctrls_common()` implement shared non-request logic; request-specific dispatch goes to `v4l2-ctrls-request.c`.
- `v4l2_g_ctrl()` and `v4l2_s_ctrl()` implement legacy integer-only `VIDIOC_G_CTRL` and `VIDIOC_S_CTRL`.
- Driver helper exports include `v4l2_ctrl_g_ctrl()`, `v4l2_ctrl_g_ctrl_int64()`, `__v4l2_ctrl_s_ctrl()`, `__v4l2_ctrl_s_ctrl_int64()`, `__v4l2_ctrl_s_ctrl_string()`, `__v4l2_ctrl_s_ctrl_compound()`, `__v4l2_ctrl_modify_range()`, and `__v4l2_ctrl_modify_dimensions()`.
- Query/event exports include `v4l2_query_ext_ctrl()`, `v4l2_queryctrl()`, `v4l2_querymenu()`, `v4l2_ctrl_subscribe_event()`, `v4l2_ctrl_sub_ev_ops`, and `v4l2_ctrl_poll()`.

## Control Flow

Extended-control get starts in `v4l2_g_ext_ctrls()`. If `cs->which` requests a media request value, the request file handles it; otherwise `v4l2_g_ext_ctrls_common()` normalizes `which`, validates the control class for empty requests, builds helper records with `prepare_ext_ctrls()`, rejects write-only controls, then walks cluster masters. For volatile current controls it copies current values to the new-value store and calls `g_volatile_ctrl`; it then returns default, request, min, max, volatile-new, or current values to userspace.

Set and try operations start in `try_set_ext_ctrls()`. Non-request operations call `try_set_ext_ctrls_common()`, which rejects attempts to change default/min/max pseudo-values, prepares helper records, validates read-only/grabbed controls, copies userspace values into `p_new`, validates pointer payloads after copying, and invokes `try_or_set_cluster()`. For a handler bound to a request object, successful set copies `p_new` to the request value instead of current hardware state. Successful try/set calls copy normalized new values back to userspace.

Legacy single-control paths are wrappers over the same internals but only support integer-compatible controls. `get_ctrl()` handles volatile refresh and current-value copying. `set_ctrl_lock()` copies a single userspace value into `p_new`, calls `set_ctrl()`, and returns the normalized current value.

Query ioctls search the handler's sorted control refs and support `NEXT_CTRL` and `NEXT_COMPOUND` traversal. Event subscription attaches `v4l2_subscribed_event` nodes to per-control `ev_subs`, optionally sending an initial event.

## Dependencies

This file depends on public V4L2 control, event, device, and ioctl headers plus private control-core helpers from `v4l2-ctrls-priv.h`. It relies on core functions such as `find_ref_lock()`, `cur_to_new()`, `new_to_req()`, `try_or_set_cluster()`, `send_initial_event()`, and `send_event()`. Request paths require the request helpers in `v4l2-ctrls-request.c`. Userspace payload transfers use `copy_to_user()` and `copy_from_user()` through the control pointer helpers.

## Integration Points

- `v4l2-ioctl.c` calls these APIs to implement control-related ioctls when a `video_device` or `v4l2_fh` has a control handler.
- `v4l2-ctrls-core.c` owns allocation, validation type ops, cluster setting, event generation, and value storage.
- `v4l2-ctrls-request.c` supplies `V4L2_CTRL_WHICH_REQUEST_VAL` semantics for media requests.
- Driver callbacks in `struct v4l2_ctrl_ops` are invoked through core helpers for `g_volatile_ctrl`, `try_ctrl`, and `s_ctrl`.
- Event delivery uses `media/v4l2-event.h` and per-filehandle event queues.

## Risks

Extended controls are only best-effort atomic, as noted by the file comments: validation aims to prevent invalid sets from changing hardware, but low-level driver errors can leave partially applied clusters. Cluster helper linking depends on handler lock discipline and sorted refs. Pointer and dynamic-array controls carry memory pressure and size-validation risk, including `-ENOSPC` size negotiation and request-array allocation failures. Legacy `G/S_CTRL` does not support compound controls and can only safely operate on integer-like controls. Event feedback suppression depends on passing the initiating filehandle correctly.

## Test/Build Signals

Build signals include successful compilation of the media V4L2 core and drivers using standard, custom, compound, and dynamic-array controls. Runtime signals include `v4l2-compliance` control tests for query, menu traversal, legacy `G/S_CTRL`, extended get/try/set, read-only/write-only/grabbed behavior, volatile controls, control clusters, autoclusters, dynamic arrays, and request controls. Event tests should cover subscribe/unsubscribe, initial events, merge/replace behavior, feedback suppression, and `poll()` returning `EPOLLPRI`.

# Research: sources/linux/drivers/media/v4l2-core/v4l2-ctrls-priv.h

## Purpose

This private header declares shared internals for the V4L2 controls framework implementation files. It is not a userspace or driver-facing API; it coordinates helper macros, inline utilities, and cross-file function prototypes among the core, uAPI, and request-control implementation files.

## Important APIs/Data Structures

- `dprintk(vdev, fmt, ...)` emits control-framework debug messages when `V4L2_DEV_DEBUG_CTRL` is enabled on a video device.
- `has_op(master, op)` and `call_op(master, op)` centralize optional `struct v4l2_ctrl_ops` callback dispatch.
- `node2id()` extracts a control ID from a `struct v4l2_ctrl_ref` list node.
- `is_cur_manual()` and `is_new_manual()` test autocluster manual-mode state from current and new master-control values.
- `user_flags()` adds `V4L2_CTRL_FLAG_HAS_PAYLOAD` for pointer-valued controls before flags are exposed to userspace.
- Prototypes expose private helpers from `v4l2-ctrls-core.c`, `v4l2-ctrls-api.c`, and `v4l2-ctrls-request.c`.

## Control Flow

This header has no standalone runtime flow. It shapes control flow in the implementation files by providing callback macros and shared helpers. The API layer uses `dprintk()` for validation diagnostics, `find_ref*()` for lookup, and `try_or_set_cluster()` for set/try operations. The core uses `is_cur_manual()`/`is_new_manual()` for autocluster flag transitions. The request layer uses value-copy helpers and common get/set implementations to avoid duplicating control semantics.

## Dependencies

The header assumes V4L2 control, filehandle, video device, and media request types are already visible through including translation units. It references `struct v4l2_ctrl`, `struct v4l2_ctrl_ref`, `struct v4l2_ctrl_handler`, `struct v4l2_fh`, `struct video_device`, `struct media_device`, and `struct v4l2_ext_controls`.

## Integration Points

- Included by `v4l2-ctrls-core.c`, `v4l2-ctrls-api.c`, and `v4l2-ctrls-request.c`.
- Connects non-exported control internals across files while exported symbols remain in the public media headers.
- Its callback helpers mediate driver `v4l2_ctrl_ops` calls from both the API and core paths.
- Its request prototypes let the API file route `V4L2_CTRL_WHICH_REQUEST_VAL` operations to the request file.

## Risks

Because this header exposes internal contracts, changing a prototype or helper semantics can break multiple control-framework files at once. `call_op()` returns zero when a callback is absent, so callers must treat missing operations as successful no-ops only where that is semantically correct. `user_flags()` controls ABI-visible payload reporting; mistakes can make pointer controls unusable from userspace. The manual-mode helpers assume the first cluster entry is the autocluster master and that its scalar values are valid.

## Test/Build Signals

The primary signal is a successful V4L2 core build, since this header is compiled through all control implementation files. Runtime signals are indirect: clustered controls, autoclusters, request controls, pointer controls, debug logging, and optional driver callback paths should all behave consistently. Any change here warrants building with request API, media controller, and representative V4L2 drivers enabled.

# Research: sources/linux/drivers/media/usb/uvc/uvc_ctrl.c

## Purpose
This file implements UVC control discovery, mapping, query, set, event, extension-unit, and restore logic. It translates device-level UVC controls into V4L2 controls, caches control values and bounds, applies control transactions to hardware, and reports asynchronous control changes to V4L2 event subscribers.

## Important APIs/data structures
Static `uvc_ctrls[]` describes standard UVC controls by GUID, selector, bit index, size, and capability flags. `uvc_ctrl_mappings[]` maps UVC controls onto V4L2 IDs, types, bit offsets, menu masks, master/slave relationships, and custom get/set handlers. Runtime state is stored in `struct uvc_control`, `struct uvc_control_info`, `struct uvc_control_mapping`, `struct uvc_video_chain`, and `struct uvc_fh`. Exported entry points include `uvc_query_v4l2_ctrl()`, `uvc_query_v4l2_menu()`, `uvc_ctrl_is_accessible()`, `uvc_ctrl_begin()`, `__uvc_ctrl_commit()`, `uvc_ctrl_get()`, `uvc_ctrl_set()`, `uvc_xu_ctrl_query()`, `uvc_ctrl_restore_values()`, `uvc_ctrl_init_device()`, `uvc_ctrl_cleanup_fh()`, and `uvc_ctrl_cleanup_device()`.

## Control flow
Device initialization calls `uvc_ctrl_init_device()`, which initializes async event work and scans each video chain. `uvc_ctrl_init_chain()` walks entities with control bitmaps, prunes known-bad controls, allocates `struct uvc_control` arrays, initializes standard controls from `uvc_ctrls[]`, queries device flags when possible, and attaches default mappings from `uvc_ctrl_mappings[]`. Query paths find controls under `ctrl_mutex`, populate hardware caches with GET_DEF/MIN/MAX/RES as needed, translate raw UVC bytes into V4L2 values, and fill V4L2 query/menu structures. Set paths begin a transaction, validate access and master/slave constraints, clamp values, load current values for read-modify-write mappings, write new mapped bits into the current cache, mark controls dirty, then commit entity-by-entity with UVC SET_CUR requests or roll back from backups. Status interrupt paths call `uvc_ctrl_status_event()` directly or through scheduled async work, clear stale cache, release pending async handles, and send V4L2 control events.

## Dependencies
The file depends on Linux USB control requests, UVC class constants, V4L2 control and event APIs, workqueues, atomics, user-copy helpers for extension-unit ioctls, and shared driver declarations from `uvcvideo.h`. Hardware I/O is routed through `uvc_query_ctrl()` and optional entity-specific `get_cur`/`get_info` callbacks such as GPIO privacy controls.

## Integration points
`uvc_driver.c` builds entities and chains that this file populates with controls. V4L2 ioctl code outside this work item calls the query/get/set/access functions. UVC status handling calls the status-event helpers. Suspend/resume uses `uvc_ctrl_restore_values()` after reset. Userspace extension-unit APIs use `uvc_xu_ctrl_query()` and `uvc_ctrl_add_mapping()` to reach vendor controls.

## Risks
Many devices are non-compliant, so the code carries blacklists, fixups, retries, and fallback behavior; changing these paths can break specific hardware. Control cache state must stay consistent across transactions, async events, rollback, and resume. Compound and menu mappings require size, offset, and mask validation to avoid malformed data exposure. Async controls hold power-management references until completion; leaked handles can hold devices active. User-provided XU mappings are bounded by `UVC_MAX_CONTROL_MAPPINGS` to limit memory growth.

## Test/build signals
Build signals include successful linking with UVC V4L2 ioctl/status code and no unresolved control symbols. Runtime signals include correct `VIDIOC_QUERY_EXT_CTRL` enumeration, menu querying, get/set extended controls, inactive flags for auto/manual slave controls, V4L2 control events on async updates, working XU query/mapping ioctls, and restored modified controls after resume.

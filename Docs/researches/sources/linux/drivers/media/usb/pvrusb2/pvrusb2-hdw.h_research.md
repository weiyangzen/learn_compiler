# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-hdw.h

## Purpose

`pvrusb2-hdw.h` is the public hardware-layer API for the pvrusb2 driver. It exposes the opaque `struct pvr2_hdw` handle, driver control lookup, device identity, streaming, state, tuner/crop queries, firmware dump helpers, low-level reset/GPIO/debug hooks, and V4L minor number storage used by higher layers.

## Important APIs and Data Structures

The file defines private control IDs such as `PVR2_CID_STDCUR`, `PVR2_CID_INPUT`, `PVR2_CID_FREQUENCY`, and crop capability IDs. It also defines legal input values for TV, DTV, composite, S-video, and radio.

`enum pvr2_config` selects stream payload configuration: empty, MPEG, VBI, PCM, or raw video. `enum pvr2_v4l_type` indexes video, VBI, and radio minor numbers. `PVR2_STATE_*` constants define master device states from dead/cold/warm/error through ready/run.

Public API groups include lifecycle (`pvr2_hdw_create`, `pvr2_hdw_initialize`, `pvr2_hdw_destroy`, `pvr2_hdw_disconnect`), identity (`pvr2_hdw_get_unit_number`, `pvr2_hdw_get_bus_info`, `pvr2_hdw_get_device_identifier`, `pvr2_hdw_get_type`), controls (`pvr2_hdw_get_ctrl_by_index`, `pvr2_hdw_get_ctrl_by_id`, `pvr2_hdw_commit_ctl`), streaming (`pvr2_hdw_set_streaming`, `pvr2_hdw_get_video_stream`), device commands (`pvr2_send_request`, `pvr2_write_register`, reset helpers, GPIO helpers), and diagnostics (`pvr2_hdw_get_debug_info_*`, `pvr2_hdw_state_report`, `pvr2_hdw_trigger_module_log`).

## Control Flow

Higher layers create a hardware object during USB probe, call second-stage initialization with a state callback, then use control handles and streaming functions. Control changes are staged in the hardware object and committed by `pvr2_hdw_commit_ctl`, which lets the hardware state machine apply them safely.

Streaming is requested through `pvr2_hdw_set_streaming`. The implementation drives the asynchronous hardware pipeline until the master state reaches `PVR2_STATE_RUN` or an error state.

## Dependencies

This header depends on Linux USB and V4L2 headers, `media/v4l2-dev.h`, `pvrusb2-io.h`, and `pvrusb2-ctrl.h`. It deliberately hides `struct pvr2_hdw` internals from callers.

## Integration Points

`pvrusb2-main.c` reaches this layer through context creation. V4L2 and sysfs layers use the identity, control, stream, and state APIs. `pvrusb2-i2c-core.c` and lower internal modules use the low-level command APIs, while `pvrusb2-io.c` supplies the stream type returned by `pvr2_hdw_get_video_stream`.

## Risks

The header exposes low-level commands such as `pvr2_send_request`, `pvr2_write_register`, reset operations, and firmware retrieval helpers. Those calls can disrupt device state if used outside the hardware layer’s locking and state-machine expectations.

The master state constants are simple integers rather than an enum, so misuse is not type checked. Public minor-number storage is acknowledged as a layering hack in the source comments, creating coupling between hardware and V4L registration.

## Test and Build Signals

Compile-time validation should include all higher layers that include this API. Runtime signals include successful USB probe and disconnect, sysfs/V4L control enumeration, streaming transitions to `PVR2_STATE_RUN`, and diagnostics through `pvr2_hdw_state_report`. Low-level command helpers require hardware or USB-level tests because ordinary unit tests cannot validate FX2 behavior.

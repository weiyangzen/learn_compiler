# Research: sources/linux/drivers/media/pci/cx18/cx18-streams.h

## Purpose
Declares the stream lifecycle and firmware-queue interfaces for cx18, plus inline helpers that identify enabled streams and schedule MDLs back to firmware.

## Important APIs/Data Structures
Exports lookup/setup/register/cleanup functions, `CX18_ENC_STREAM_TYPE_IDX_FW_MDL_MIN`, `cx18_stream_rotate_idx_mdls`, `cx18_out_work_handler`, capture start/stop functions, and `cx18_stop_all_captures`. Inline helpers include `cx18_stream_enabled`, `cx18_stream_load_fw_queue`, and `cx18_stream_put_mdl_fw`.

## Control Flow
`cx18_stream_enabled` treats V4L2 devices, enabled DVB TS streams, and configured IDX buffers as active. `cx18_stream_put_mdl_fw` returns an MDL to `q_free` and schedules `out_work_order`; the worker later pushes MDLs into firmware-facing busy state.

## Dependencies
Depends on `struct cx18`, `struct cx18_stream`, `struct cx18_mdl`, stream type constants, workqueue scheduling, and queue helpers from `cx18-queue.h`.

## Integration Points
Included by capture code, interrupt handlers, queue code, DVB paths, and file operations that need stream lookup or MDL recycling.

## Risks
The inline MDL recycling path is asynchronous; callers must not assume immediate firmware ownership after `cx18_stream_put_mdl_fw`. Enabled-stream logic is also part of cleanup/start validation, so broadening it can expose uninitialized stream fields.

## Test/Build Signals
Compile-time failures indicate missing stream fields or helper declarations. Runtime validation is successful stream start/stop and continued MDL recycling without stalls.

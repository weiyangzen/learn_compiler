# Research: sources/linux/drivers/media/platform/qcom/iris/iris_common.c

## Purpose
`iris_common.c` provides shared stream and vb2 helpers used by encoder and decoder paths. It converts vb2 buffers into Iris metadata, records timestamp side metadata, drives stream-on sequencing for input/output queues, and performs session streamoff cleanup.

## Important APIs/data structures
Exports include `iris_vb2_buffer_to_driver()`, `iris_set_ts_metadata()`, `iris_process_streamon_input()`, `iris_process_streamon_output()`, and `iris_session_streamoff()`. It works with `struct iris_inst`, `struct iris_buffer`, `struct iris_ts_metadata`, V4L2 m2m queues, `iris_hfi_command_ops`, and instance state/sub-state flags.

## Control flow
`iris_vb2_buffer_to_driver()` copies vb2 plane fd, length, offsets, bytesused, flags, and timestamp into an `iris_buffer`. `iris_set_ts_metadata()` stores timecode and timestamp-source flags in a circular per-instance array. Input stream-on scales power, starts the output-plane firmware port, handles decoder pause conditions during drain/DRC/first-IPSC, updates state, and clears `last_buffer_dequeued`. Output stream-on may reallocate input internal buffers for first-IPSC or DRC, set stage/pipe controls, resume paused input, start the capture firmware port, and clear sub-state flags. Streamoff maps the V4L2 plane to a buffer type, sends `session_stop`, updates state, and completes deferred buffers; errors kill the session and flush deferred buffers.

## Dependencies
The file depends on V4L2 m2m APIs, `iris_ctrls.h`, `iris_instance.h`, `iris_power.h`, state helpers, and buffer helpers from `iris_buffer.c`.

## Integration points
V4L2 vb2 operations call these helpers around STREAMON/STREAMOFF and buffer preparation. HFI operations are abstracted through `inst->core->hfi_ops`, so both gen1 and gen2 firmware paths use the same high-level sequencing.

## Risks
Sub-state sequencing is subtle: DRC, drain, input pause, output pause, and first-IPSC must be cleared or set in the right order. Streamoff error handling intentionally closes the firmware session and marks the instance error, so partial failures affect later ioctls.

## Test/build signals
Relevant signals are successful stream-on for both queues in decoder and encoder modes, DRC resume after source-change events, drain resume, deferred buffer completion during streamoff, and no stuck pause sub-states after queue restarts.

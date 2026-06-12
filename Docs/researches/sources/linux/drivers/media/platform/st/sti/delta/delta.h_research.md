# Research: sources/linux/drivers/media/platform/st/sti/delta/delta.h

## Purpose
This header defines the shared DELTA decoder model: instance/device state, stream and frame metadata, buffer wrappers, firmware IPC context, decoder operation table, and helper declarations.

## Important APIs/data structures
Key types include `enum delta_state`, `struct delta_streaminfo`, `struct delta_au`, `struct delta_frameinfo`, `struct delta_frame`, `struct delta_dts`, `struct delta_buf`, `struct delta_ipc_ctx`, `struct delta_ipc_param`, `struct delta_dec`, `struct delta_ctx`, and `struct delta_dev`. It also defines frame lifecycle bits and helper functions such as `frame_type_str`, `frame_field_str`, `frame_state_str`, `delta_get_frameinfo_default`, `delta_recycle_default`, `delta_get_free_frame`, `delta_get_sync`, and `delta_put_autosuspend`.

## Control flow
There is no direct runtime flow. The structures describe a state machine from waiting for format, waiting for streaminfo, ready, waiting for EOS, to EOS. Decoder backends implement `delta_dec` ops that the V4L2 core calls during stream start, decode, frame retrieval, recycling, flush, and drain.

## Dependencies
The header includes Linux rpmsg, V4L2 device/mem2mem, and `delta-cfg.h`. Many fields rely on vb2/V4L2 buffer, pixel format, crop, colorspace, and runtime PM conventions.

## Integration points
Every DELTA implementation file uses this header. It is the contract between `delta-v4l2.c`, IPC/memory/debug helpers, and codec backends such as MJPEG.

## Risks
The fixed arrays sized by `DELTA_MAX_FRAMES` and `DELTA_MAX_DECODERS` must match configuration. Decoder ops have strict sequencing preconditions; violating them can produce missing streaminfo, frame starvation, or unrecycled references. Frame state strings are diagnostic only and must not substitute for state validation.

## Test/build signals
Compilation validates the shared type contract. Runtime signals include correct state transitions, balanced PM helper calls, frame lifecycle strings matching observed queues, and decoder ops working through the same `delta_ctx` fields.

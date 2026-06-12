# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-ipc.h

## Purpose
This header declares the DELTA firmware IPC API used by decoder backends.

## Important APIs/data structures
The API includes `delta_ipc_init`, `delta_ipc_exit`, `delta_ipc_open`, `delta_ipc_set_stream`, `delta_ipc_decode`, and `delta_ipc_close`. The comments define the contract for `struct delta_ipc_param`, shared IPC buffers, and opaque decoder handles.

## Control flow
There is no executable flow. The documented sequence is initialize rpmsg support, open a firmware decoder with codec-specific parameters, set stream/decode using data inside the shared IPC buffer, then close the firmware instance.

## Dependencies
The declarations rely on DELTA types such as `struct delta_dev`, `struct delta_ctx`, `struct delta_ipc_param`, and `struct delta_buf` from `delta.h`.

## Integration points
`delta-mjpeg-dec.c` uses this interface to open the JPEG firmware decoder and issue decode requests. `delta-v4l2.c` initializes and exits IPC as part of platform driver lifecycle.

## Risks
The header explicitly requires set-stream/decode parameter memory to reside inside the shared IPC buffer. Violating that contract causes runtime validation failures in `delta-ipc.c`. Codec code must size the shared buffer for the largest command/status pair it will use.

## Test/build signals
Successful compilation verifies signature agreement with `delta-ipc.c`. Runtime validation is successful MJPEG firmware open/decode/close over rpmsg without timeout or invalid-buffer errors.

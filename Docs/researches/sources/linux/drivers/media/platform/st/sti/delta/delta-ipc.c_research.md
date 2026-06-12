# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-ipc.c

## Purpose
This file implements synchronous host-to-firmware IPC for DELTA decoders over rpmsg. It opens firmware decoder instances, passes stream/decode command parameters through a shared DMA buffer, waits for callbacks, and closes instances.

## Important APIs/data structures
Exported APIs are `delta_ipc_init`, `delta_ipc_exit`, `delta_ipc_open`, `delta_ipc_set_stream`, `delta_ipc_decode`, and `delta_ipc_close`. Message structures include `delta_ipc_header_msg`, open/set-stream/decode/close messages, and callback messages. `struct delta_ipc_ctx` in `delta.h` stores callback error, firmware handle, completion, and the shared IPC buffer.

## Control flow
`delta_ipc_open` validates rpmsg availability and parameters, allocates a contiguous shared buffer, copies open parameters into it, sends `DELTA_IPC_OPEN`, waits up to `IPC_TIMEOUT`, and returns a handle plus buffer. Set-stream and decode validate that parameter/status pointers are inside the shared buffer, convert virtual addresses to physical addresses, send rpmsg commands, wait for completion, and propagate firmware errors. The rpmsg callback validates the sanity tag and host handle, stores the firmware handle/error, and completes the waiting thread. Init/exit register and unregister the embedded rpmsg driver.

## Dependencies
The file depends on Linux rpmsg, completions, DMA memory helpers from `delta-mem.c`, and DELTA structures from `delta.h`.

## Integration points
Codec backends such as MJPEG use this API to communicate with firmware while `delta-v4l2.c` owns the outer mem2mem scheduling and PM lifecycle. The rpmsg device is stored on `struct delta_dev`.

## Risks
Pointer-range validation for shared memory is critical; invalid virtual pointers could produce bad firmware physical addresses. Timeouts, missing rpmsg endpoints, stale callbacks, or mismatched handles result in decode failure and `sys_errors`. Shared message structs must remain firmware-compatible.

## Test/build signals
Build requires `RPMSG` from Kconfig. Runtime signals include rpmsg probe binding, successful open callback, set-stream/decode completions before timeout, correct firmware error propagation, and clean close/free of the IPC DMA buffer.

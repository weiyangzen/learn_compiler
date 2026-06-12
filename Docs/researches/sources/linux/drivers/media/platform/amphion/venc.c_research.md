# Research: sources/linux/drivers/media/platform/amphion/venc.c

## Purpose

This file implements the V4L2 memory-to-memory encoder front end for Amphion VPU hardware. It negotiates raw-output and compressed-capture formats, exposes encoder controls, starts/stops firmware encode sessions, allocates firmware-requested memory resources, submits raw frames, and converts firmware completion messages into encoded V4L2 capture buffers.

## Important APIs/Data Structures

- `venc_formats[]` declares raw input formats, compressed H.264 capture output, plane counts, default sizes, and sibling formats.
- `struct venc_t` is the encoder private state. It owns `struct vpu_encode_params`, CPB size, memory-resource buffers, encoded-frame list, queue-enable mask, counters, bitrate/key-frame state, wait queue, and stop flags.
- `struct venc_frame_t` stores one firmware-completed encoded frame until a capture buffer is available.
- `venc_ioctl_ops`, `venc_fops`, and `venc_inst_ops` connect the file to V4L2 ioctl handling and generic VPU instance callbacks.
- Public entry points are `venc_get_ioctl_ops()` and `venc_get_fops()`.

## Control Flow

- `venc_open()` allocates the generic instance and encoder state, installs `venc_inst_ops`, sets `VPU_CORE_TYPE_ENC`, initializes the encoded-frame list and wait queue, then calls common V4L2 open and default setup.
- `venc_init()` sets conservative rate-control defaults, initializes default NV12M input and H.264 capture formats, and sets a 30 fps timeperframe.
- Format and parameter ioctls update `vpu_encode_params`: output queue controls input format/stride/source size/crop/color; capture queue controls codec format and output size; `S_PARM` rationalizes frame rate.
- V4L2 controls in `venc_op_s_ctrl()` update profile, level, bitrate/rate-control, GOP, B-frame, QP, force-key-frame, CPB, and SAR parameters. Bitrate changes set a flag for runtime `VPU_CMD_ID_UPDATE_PARAMETER`.
- `venc_start_session()` waits until both output and capture queues are enabled, initializes the firmware instance, allocates/configures the stream buffer, sends encode params, runs `CONFIGURE_CODEC` to receive memory requests, configures resources, then starts firmware and drains already-queued output buffers.
- `venc_process_output()` submits a raw frame via `vpu_iface_input_frame()`, applies force-key-frame and bitrate updates, marks the source buffer in use, and waits for firmware input-done/encoded-done callbacks.
- `venc_frame_encoded()` queues firmware `vpu_enc_pic_info` into `venc->frames`; `venc_get_one_encoded_frame()` matches source metadata, copies encoded bytes out of the circular stream buffer, updates firmware rptr, fills capture metadata, and completes capture buffers.
- `venc_stop_session()` disables queue participation, requests EOS/stop if needed, waits for `venc_stop_done()`, frees stream/memory resources, clears pending encoded frames, and returns to `DEINIT`.

## Dependencies

- Common VPU services from `vpu_core.c`, `vpu_cmds.c`, `vpu_helpers.c`, `vpu_rpc.h`, and `vpu_v4l2.h`.
- Firmware-specific encoder operations are reached through `vpu_iface_*`; for i.MX8Q this maps to Windsor operations in `vpu_rpc.c`.
- V4L2 mem2mem, controls, videobuf2, rational frame-rate helpers, and buffer metadata APIs provide the userspace-facing behavior.
- Constants and packet structs come from `vpu_defs.h` and `vpu_codec.h`.

## Integration Points

- The common V4L2 layer obtains encoder operations through `venc_get_ioctl_ops()` and `venc_get_fops()`.
- `vpu_msgs.c` calls encoder callbacks for memory requests, input completion, encoded frame completion, and stop completion.
- `venc_request_mem_resource()` configures firmware memory resources in response to `VPU_MSG_ID_MEM_REQUEST` and is required before `START` can succeed.
- The stream buffer is shared with firmware: encoded bytes are copied to capture buffers and then acknowledged by updating firmware read pointers.
- Debugfs instance output calls `venc_get_debug_info()` for profile, rate-control, crop, counters, colorspace, and skipped-startcode statistics.

## Risks

- Start requires both queues and a successful firmware memory request. Missing or partial memory-resource setup turns into queue errors and `-ENOMEM`.
- Encoded-frame ordering depends on `venc->frames`, source sequence matching, and capture-buffer availability; bugs can leak frames or mismatch timestamps.
- Runtime bitrate update is only sent during output processing, so a control change with no subsequent input buffer may not reach firmware immediately.
- `venc_precheck_encoded_frame()` strips leading bytes before the H.264 start code; false positives or stream-buffer pointer mistakes can corrupt encoded output.
- Stop waits for firmware with a timeout and marks the core hang mask on failure, so tests must cover EOS and timeout recovery.

## Test/Build Signals

- Build signal: successful compilation resolves `venc_get_ioctl_ops()`, `venc_get_fops()`, and all `vpu_iface_*` encoder hooks.
- V4L2 signal: querycap, format enumeration, frame-size/frame-interval enumeration, crop selection, controls, and encoder commands should behave consistently.
- Firmware signal: a healthy encode run sees memory request, start done, frame input done, encode done, stop done, and capture buffers with payloads.
- Debug signal: debugfs counters should show input, encoded, ready, stopped, bitrate, GOP, crop, and skipped-byte values changing under workload.

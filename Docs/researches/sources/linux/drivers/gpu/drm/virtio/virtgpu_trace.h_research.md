# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_trace.h

## Purpose
Declares tracepoints for virtio-gpu command queueing and command responses.

## Important APIs/Data Structures
`DECLARE_EVENT_CLASS(virtio_gpu_cmd)` captures virtqueue device/index/name, command type, flags, fence id, context id, free descriptor count, and sequence number. `virtio_gpu_cmd_queue` and `virtio_gpu_cmd_response` instantiate the event class.

## Control Flow
No normal runtime control flow beyond tracepoint definitions. Included by trace point creation and by command queue code that emits events.

## Dependencies
Uses Linux tracepoint infrastructure, virtqueue fields, `struct virtio_gpu_ctrl_hdr`, endian conversion helpers, and `TRACE_INCLUDE_PATH` for generated trace code.

## Integration Points
`virtgpu_trace_points.c` defines `CREATE_TRACE_POINTS` for this header. Virtqueue command code outside this subset can emit queue/response events.

## Risks
Trace field layout must match command header types and virtqueue lifetime. Include path must stay correct relative to kernel trace generation.

## Test/Build Signals
Build verifies trace generation. Runtime signals are available `virtio_gpu:*` trace events showing queued commands and responses.

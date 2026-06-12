# Research: sources/linux/drivers/media/platform/amphion/vpu_rpc.h

## Purpose
`vpu_rpc.h` defines the Amphion VPU firmware RPC abstraction. It describes shared command/message ring metadata, event packets, firmware-facing operation hooks, and inline wrappers used by encoder/decoder/session code to hide firmware-family differences.

## Important APIs/Data Structures
- `struct vpu_rpc_buffer_desc` models a firmware ring or stream buffer with `wptr`, `rptr`, `start`, and `end` offsets.
- `struct vpu_shared_addr` stores the mapped RPC interface, command/message descriptors, backing virtual memory, boot address, owning `vpu_core`, and firmware-private host control data.
- `struct vpu_rpc_event_header` and `struct vpu_rpc_event` are the generic command/message packet layout.
- `struct vpu_iface_ops` is the central backend contract. It includes capability checks, core power hooks, RPC initialization, command/message packing, stream-buffer management, memory resource registration, codec parameter programming, frame input, and optional send-command hooks.
- Inline wrappers such as `vpu_iface_init()`, `vpu_iface_pack_cmd()`, `vpu_iface_input_frame()`, `vpu_iface_set_encode_params()`, and `vpu_iface_get_stream_buffer_desc()` validate hooks and instance ids before dispatching to the backend.

## Control Flow
The common driver retrieves an operation table through `vpu_core_get_iface()` or `vpu_inst_get_iface()`. Core setup calls `vpu_iface_init()`, which invokes the backend `init_rpc`, assigns `core->iface`, links `shared->core`, and checks that the backend did not exceed the allocated RPC buffer. Runtime paths then use small wrappers to configure log/system/stream state, pack/send commands, receive/unpack firmware messages, and update stream buffers. Instance-facing wrappers reject negative instance ids for per-stream calls before entering firmware-specific code.

## Dependencies
This header depends on V4L2/videobuf2 buffer types and Amphion-local types from `vpu_codec.h`, plus forward declarations supplied by including translation units for `vpu_core`, `vpu_inst`, `vpu_buffer`, and codec parameter structures. It is consumed by firmware backends such as Windsor and Malone and by command/session code that should not know the concrete RPC layout.

## Integration Points
- Firmware backend files implement `struct vpu_iface_ops` members and are selected by `vpu_core_get_iface()`.
- V4L2 buffer processing calls `vpu_iface_input_frame()` to hand vb2 buffers to firmware-specific descriptors.
- Session command helpers depend on `pack_cmd`, `send_cmd_buf`, `receive_msg_buf`, `convert_msg_id`, and `unpack_msg_data`.
- Stream-buffer helpers bridge V4L2 memory queues and firmware read/write pointers.

## Risks
- Many wrappers return permissive defaults when hooks are absent, such as accepting codecs/formats or returning powered-on state. That keeps old backends simple but can mask missing backend implementation.
- Per-instance wrappers rely on `inst->id >= 0`; callers must ensure registration/teardown cannot race with RPC operations.
- `vpu_iface_config_stream_buffer()` checks 32-bit physical range and 4-byte alignment, but other memory resource paths trust backend validation.
- The inline API surface is broad, so mismatched semantics between backends can cause common driver behavior differences that are difficult to see at compile time.

## Test/Build Signals
No build was run for this report. Strong compile signals are that all backend operation prototypes must match `struct vpu_iface_ops`, and source files including this header must already provide complete definitions for fields accessed in inline functions, such as `core->type`, `core->iface`, `inst->core`, and `inst->id`.

# Research: sources/linux/drivers/media/platform/amphion/vpu.h

## Purpose

This header defines the central shared types for the Amphion VPU driver. It is the contract between the platform device, per-core firmware drivers, V4L2 encoder/decoder instances, mailbox transport, DMA buffers, and instance callback operations.

## Important APIs/Data Structures

- `enum imx_plat_type` and `enum vpu_core_type` identify supported SoC families and encoder/decoder core classes.
- `struct vpu_resources` stores SoC-level setup/reset callbacks and register base metadata.
- `struct vpu_dev` is the parent VPU device with MMIO base, core list, V4L2/media devices, encoder/decoder function descriptors, power/reference callbacks, and debugfs root.
- `struct vpu_core` represents one firmware core. It holds MMIO base, resources, instance bitmap/list, firmware/RPC/log/activity buffers, mailboxes, command/message synchronization, workqueues, and interface private data.
- `struct vpu_inst` is the common per-file/session object used by both encoder and decoder paths. It carries V4L2 file/control state, core binding, command queues, FIFOs, formats, crop, stream buffer, counters, and callback table.
- `struct vpu_inst_ops` defines codec-specific callbacks for controls, start/stop, buffer processing, firmware events, memory requests, debugging, and frame-store attachment.
- `struct vpu_format`, `struct vpu_core_resources`, `struct vpu_buffer`, and `struct vpu_frame_info` are shared format/resource/buffer descriptors.

## Control Flow

- The platform driver allocates `struct vpu_dev`; core child probes allocate `struct vpu_core` and attach it to `vpu_dev->cores`.
- V4L2 open paths allocate a `struct vpu_inst`, fill codec-specific `ops`, `formats`, and `priv`, then pass it to common V4L2/core code.
- Core acquisition fills `inst->core`, assigns an instance id from `core->instance_mask`, and links `inst` into `core->instances`.
- Firmware commands and messages use fields in `vpu_inst` and `vpu_core`: command queues, pending command, ack wait queue, flow history, FIFOs, and work items.
- Codec front ends operate mostly through `vpu_inst_ops`, allowing generic V4L2 and message code to call encoder/decoder-specific behavior without knowing private state layouts.

## Dependencies

- Kernel APIs: V4L2 device/control/mem2mem, mailbox framework, kfifo, workqueues, wait queues, completions, mutexes, atomics, DMA addresses, and debugfs dentries.
- Amphion companion headers provide command IDs, codec parameter structs, RPC interface operations, V4L2 helpers, and core APIs.
- The definitions assume videobuf2 constants such as `VIDEO_MAX_PLANES` and V4L2 buffer types.

## Integration Points

- Included by nearly every file in this driver subset; it is the shared ABI for local C modules.
- `vpu_inst_ops` is filled by `vdec.c` and `venc.c`, then consumed by common V4L2 and message dispatch code.
- `vpu_core` fields are initialized in `vpu_core.c`, used by mailbox/RPC/command/message code, and exposed through debugfs.
- `vpu_dev` fields are initialized in `vpu_drv.c` and used by core registration plus V4L2 function registration.

## Risks

- This header centralizes ownership conventions but does not enforce them. Misusing `core->lock`, `cmd_lock`, or `inst->lock` can race lifetime, queue, and firmware event handling.
- `enum vpu_codec_state` includes a misspelled dynamic-resolution state name; callers must use the exact identifier consistently.
- `VPU_CORE_TYPE_DEC` is `0x10` while `VPU_CORE_TYPE_ENC` is `0`; array indexing by core type is unsafe unless explicitly handled.
- Many pointers are optional or initialized later, so null checks and state checks are required across call sites.

## Test/Build Signals

- Build signal: all Amphion modules compile against these declarations without duplicate or missing struct definitions.
- Runtime signal: instance debugfs should reflect fields from `vpu_inst` and `vpu_core`, including state, formats, kfifo length, and flow history.
- Integration signal: encoder and decoder sessions both exercise the same core, command, mailbox, and message fields with different `vpu_inst_ops`.

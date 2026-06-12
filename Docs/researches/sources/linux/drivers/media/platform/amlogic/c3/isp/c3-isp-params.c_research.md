# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-params.c

## Purpose

This file implements the C3 ISP metadata-output video node used by userspace 3A and image-processing algorithms to submit ISP parameter blocks. It validates queued parameter buffers, copies them into driver-owned scratch memory, applies supported blocks to hardware registers before or during streaming, and completes metadata-output buffers on frame boundaries.

## Important APIs/Data Structures

- `union c3_isp_params_block` overlays the common block header with all supported block payloads: AWB gains/config, AE config, AF config, post-gamma, CCM, CSC, and BLC.
- `c3_isp_params_handlers[]` maps parameter block type IDs to hardware programming functions.
- `c3_isp_params_block_types_info[]` declares block sizes for `v4l2_isp_params_validate_buffer()`.
- `struct c3_isp_params` owns the metadata video node, vb2 queue, pending-buffer list, spinlock, mutex, current buffer, and V4L2 meta format.
- `c3_isp_params_pre_cfg()` programs default disabled blocks and optionally applies the first pending userspace configuration before streaming.

## Control Flow

- Userspace queues `V4L2_META_FMT_C3ISP_PARAMS` buffers to a `V4L2_BUF_TYPE_META_OUTPUT` queue backed by vmalloc memory.
- `c3_isp_params_vb2_buf_prepare()` verifies buffer size, copies the userspace payload into the internal `cfg` buffer, and validates block layout and sizes using V4L2 ISP helpers.
- `c3_isp_params_vb2_buf_queue()` appends prepared buffers to the pending list under `buff_lock`.
- `c3_isp_params_cfg_blocks()` walks the validated `data` area by `header.size` and dispatches each block through the handler table.
- `c3_isp_params_isr()` takes one pending buffer per frame-end interrupt, applies its blocks, stamps sequence/time/field, and completes it as done.

## Dependencies

- Uses public C3 ISP configuration structures from `<linux/media/amlogic/c3-isp-config.h>`.
- Uses V4L2 ISP parameter validation helpers from `<media/v4l2-isp.h>`.
- Uses videobuf2 vmalloc memory operations for metadata-output buffers.
- Programs ISP hardware through `c3_isp_update_bits()` and `c3_isp_write()` plus register macros from `c3-isp-regs.h`.

## Integration Points

- The params video node is registered as `c3-isp-params`, has `V4L2_CAP_META_OUTPUT | V4L2_CAP_STREAMING`, and is linked into the core's params sink pad by `c3-isp-dev.c`.
- `c3_isp_resizer.c` calls `c3_isp_params_pre_cfg()` when starting a resizer stream so initial parameters are applied before frame flow.
- `c3_isp_dev.c` calls `c3_isp_params_isr()` from the frame-end IRQ path.
- Userspace algorithms integrate by submitting `struct c3_isp_params_cfg` buffers containing one or more typed parameter blocks.

## Risks

- Block handlers index directly by `block->header.type`; correctness relies on prior validation rejecting unknown block types and invalid sizes.
- Zone coordinate and weight loops trust validated block dimensions; validation coverage must match every array indexed by AWB/AE/AF helpers.
- The current buffer pointer is protected by a spinlock and touched in pre-config and ISR paths, so lock coverage is essential to avoid queue corruption.
- Disabling many unused ISP modules in `c3_isp_params_pre_cfg()` establishes default hardware behavior; later feature additions must explicitly re-enable modules through validated parameter blocks.

## Test/Build Signals

- Build signal: all C3 ISP config UAPI structs must match the union members and `C3_ISP_PARAMS_BLOCK_*` indexes.
- Validation signal: malformed metadata buffers should fail at `VIDIOC_QBUF`/prepare time through `v4l2_isp_params_validate_buffer_size()` or `v4l2_isp_params_validate_buffer()`.
- Runtime signal: queued params buffers should complete once per frame end with matching frame sequence and monotonic timestamp.
- Hardware signal: enabling AWB/AE/AF, BLC, WB gains, gamma, CCM, or CSC in submitted blocks should change the corresponding ISP register fields.

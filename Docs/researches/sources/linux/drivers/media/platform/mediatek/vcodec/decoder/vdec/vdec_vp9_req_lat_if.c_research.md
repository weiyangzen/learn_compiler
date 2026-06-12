# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp9_req_lat_if.c

## Purpose

This file implements the MediaTek stateless VP9 decoder backend for request-API streams, with support for both pure single-core decode and LAT/core split decode. It translates V4L2 VP9 controls into firmware-visible VSI state, manages VP9 probability/count buffers, allocates resolution-dependent working buffers, and exports `vdec_vp9_slice_lat_if` for the generic decoder dispatch layer.

## Important APIs/Data Structures

- `vdec_vp9_slice_instance` is the per-stream AP-side decoder state, holding the V4L2 context, `vdec_vpu_inst`, frame counters, current resolution, DPB reference dimensions, working buffers, frame contexts, and shared VSI pointers.
- `vdec_vp9_slice_vsi` is the AP/firmware exchange block containing bitstream, frame buffer, reference buffer, motion-vector, segmentation, tile, probability, count, UBE, and decode-state fields.
- `vdec_vp9_slice_pfc` is the per-frame context passed between LAT and core, preserving a local VSI copy, reference timestamps, sequence number, and LAT/core state snapshots.
- `vdec_vp9_slice_frame_ctx`, `vdec_vp9_slice_frame_counts`, and `vdec_vp9_slice_counts_map` bridge MediaTek firmware probability/count layouts with kernel `v4l2_vp9_frame_context` and `v4l2_vp9_frame_symbol_counts`.
- The exported `vdec_vp9_slice_lat_if` supplies `.init`, `.decode`, `.get_param`, and `.deinit` callbacks matching `struct vdec_common_if`.

## Control Flow

- `vdec_vp9_slice_init()` allocates the instance, initializes the decoder VPU channel, maps the primary and core VSI blocks, records the hardware interrupt mode, and copies the firmware default VP9 frame context into a shared kernel cache.
- Decode dispatch enters `vdec_vp9_slice_decode()`, which chooses `vdec_vp9_slice_single_decode()` for `MTK_VDEC_PURE_SINGLE_CORE` and `vdec_vp9_slice_lat_decode()` for LAT/core architectures.
- Single-core decode gets a capture buffer, builds a per-frame context from `V4L2_CID_STATELESS_VP9_FRAME`, allocates/sets working buffers, sends the VSI to firmware, starts decode through `vpu_dec_start()`, waits for `MTK_VDEC_CORE`, ends the VPU transaction, then updates probability and instance state.
- LAT decode initializes `vdec_msg_queue`, dequeues a LAT buffer, prepares the LAT VSI, starts firmware decode, waits for `MTK_VDEC_LAT0` when IRQ mode is active, updates VP9 probabilities and UBE write pointers, then queues the LAT buffer for core work.
- Core decode runs via `vdec_vp9_slice_core_decode()`: it obtains a capture buffer, resolves reference buffers from timestamps, sends the core VSI, calls `vpu_dec_core()`, waits for `MTK_VDEC_CORE`, updates UBE read pointers, and returns the capture buffer to display or error paths.
- Flush passes through `vdec_vp9_slice_flush()`, waits for LAT buffers to drain on split hardware, and resets firmware state via `vpu_dec_reset()`.

## Dependencies

- V4L2 stateless VP9 controls and helper APIs from `<media/v4l2-vp9.h>`, especially probability adaptation helpers.
- Videobuf2 DMA-contiguous helpers for capture/reference DMA addresses.
- MediaTek decoder common interfaces: `vdec_drv_base.h`, `vdec_drv_if.h`, `vdec_vpu_if.h`, `vdec_msg_queue`, `mtk_vcodec_intr`, and decoder memory helpers.
- Firmware/VPU calls: `vpu_dec_init`, `vpu_dec_start`, `vpu_dec_end`, `vpu_dec_core`, `vpu_dec_core_end`, `vpu_dec_reset`, `vpu_dec_get_param`, and firmware DM address mapping.

## Integration Points

- Selected by `vdec_if_init()` for `V4L2_PIX_FMT_VP9_FRAME`.
- Consumes the request control `V4L2_CID_STATELESS_VP9_FRAME` and uses source media request objects to preserve per-frame metadata through LAT/core processing.
- Uses `ctx->dev->vdec_pdata` callbacks such as `get_cap_buffer()` and `cap_to_disp()` for buffer lifecycle integration with the decoder frontend.
- Uses `vdec_msg_queue` as the split-pipeline handoff layer between LAT and core decode.
- Reports picture information and DPB size through `GET_PARAM_PIC_INFO` and `GET_PARAM_DPB_SIZE`.

## Risks

- The file is highly ABI-sensitive: `vdec_vp9_slice_vsi`, frame context layouts, and count-table mapping must match firmware expectations exactly.
- Tile parsing directly walks the bitstream buffer and computes DMA offsets; malformed sizes or wrong header lengths can cause decode failure and must remain tightly bounds-checked.
- Probability update logic depends on correct dirty-frame-context state and on kernel VP9 helper semantics; mistakes can produce visual corruption without a simple syscall error.
- LAT/core pointer accounting uses UBE read/write DMA addresses, so error paths must update the read pointer or the split pipeline can stall.
- The source contains suspicious duplicated tokens/statements in this snapshot, including duplicate `return -EINVAL;`, duplicate `feature_value` field declarations, an extra closing brace in coefficient mapping, and a duplicated `else` in reference setup. These are strong compile/build risk signals.

## Test/Build Signals

- Kernel build should compile this file only when stateless VP9 and MediaTek vcodec support are enabled; compiler errors around duplicated fields or malformed braces would immediately flag source integrity problems.
- Runtime decode signals include successful waits for `MTK_VDEC_LAT0` and `MTK_VDEC_CORE`, valid CRC debug logs, nonzero capture payloads, and no `state.timeout` or `state.full` errors.
- Flush testing should cover EOS/seek on split hardware and verify `vdec_msg_queue_wait_lat_buf_full()` drains outstanding LAT buffers.
- VP9 conformance vectors should exercise key frames, intra-only frames, frame-context reset modes, tile grids, reference timestamps, and probability adaptation.

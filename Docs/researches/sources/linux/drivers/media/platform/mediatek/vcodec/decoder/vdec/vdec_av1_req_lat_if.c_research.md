# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_av1_req_lat_if.c

## Purpose
This file implements the MediaTek stateless AV1 decoder backend for LAT/core hardware. It exposes `vdec_av1_slice_lat_if` as a `struct vdec_common_if`, translating V4L2 stateless AV1 controls and vb2 buffers into firmware-visible VSI structures, running LAT decode, then dispatching core decode through the message queue.

## Important APIs and Data Structures
- Entry points: `vdec_av1_slice_init()`, `vdec_av1_slice_lat_decode()`, `vdec_av1_slice_get_param()`, and `vdec_av1_slice_deinit()`.
- Core worker: `vdec_av1_slice_core_decode()` consumes `struct vdec_lat_buf` objects produced by the LAT stage.
- Firmware ABI objects: `struct vdec_av1_slice_init_vsi`, `struct vdec_av1_slice_vsi`, `struct vdec_av1_slice_state`, and `struct vdec_av1_slice_mem`.
- AV1 syntax mirrors: sequence, frame, global motion, segmentation, quantization, loop filter, CDEF, loop restoration, tile, reference, and slot structures convert V4L2 controls into compact hardware parameters.
- Instance state: `struct vdec_av1_slice_instance` owns VPU handle, CDF/IQ tables, per-slot MV/CDF/segmentation buffers, tile buffer, reference slots, resolution level, and inner-racing mode.
- Per-frame context: `struct vdec_av1_slice_pfc` carries a local VSI copy, reference timestamps, and sequence number from LAT to core.

## Control Flow
Initialization allocates the instance, initializes a LAT/core VPU session, maps the firmware core VSI, checks the remote VSI size, and copies firmware-provided CDF and IQ tables into DMA memory. Decode first initializes the message queue, treats `bs == NULL` as flush, dequeues a LAT buffer, builds a per-frame context from AV1 controls, validates tile-group entries, allocates or reuses resolution-class working buffers, prepares tile and segmentation buffers, then copies the local VSI to remote firmware memory.

LAT decode starts through `vpu_dec_start()`, optionally queues the frame to core immediately in inner-racing mode, waits for LAT IRQ, ends the VPU transaction, pulls remote state back, handles trans-buffer full conditions, updates the UBE write pointer, queues the LAT buffer to the core queue, and stores updated reference slots in the instance. Core decode obtains a capture buffer, copies source metadata to the destination buffer, resolves reference timestamps to capture-buffer DMA addresses, copies the PFC VSI to the core VSI, calls `vpu_dec_core()`, waits for core IRQ, updates UBE read pointer, and marks capture output via `cap_to_disp()`.

## Dependencies
The file depends on V4L2 stateless AV1 controls (`V4L2_CID_STATELESS_AV1_FRAME`, `SEQUENCE`, and `TILE_GROUP_ENTRY`), vb2 DMA-contig helpers, MediaTek VPU helpers (`vpu_dec_init`, `vpu_dec_start`, `vpu_dec_core`, reset/end calls), `mtk_vcodec_wait_for_done_ctx()`, firmware address mapping, and `vdec_msg_queue` LAT/core buffering. Capture buffers and display completion are provided through `ctx->dev->vdec_pdata`.

## Integration Points
The exported `vdec_av1_slice_lat_if` is selected by the decoder framework for AV1 request decoding. It shares the same LAT/core queue infrastructure used by other MediaTek stateless codecs. The file consumes controls from `ctx->ctrl_hdl`, source and destination buffers from the mem2mem context, and writes decoded output readiness through the platform `cap_to_disp()` hook. `GET_PARAM_PIC_INFO`, `GET_PARAM_DPB_SIZE`, and `GET_PARAM_CROP_INFO` feed format negotiation and queue setup.

## Risks
The remote VSI layout must match firmware expectations; the code only logs a size mismatch. Tile group validation and tile DMA descriptor packing are sensitive to V4L2 control consistency. Reference slot management can fall back to slot 0 on exhaustion, which may hide corrupted reference state. LAT full handling returns success for `-EAGAIN` after requeueing, so scheduler behavior must preserve progress. Several paths update remote timeout state with `instance->vsi`, including core timeout handling, so wrong remote VSI selection could confuse firmware state.

## Test/Build Signals
Build coverage requires AV1 stateless control definitions, MediaTek decoder headers, and LAT/core queue support. Useful runtime signals are VPU init success, CDF/IQ table mapping success, no `invalid tge_size` logs, no LAT/core timeout logs, stable UBE pointer updates, and CRC debug output from LAT and core. Functional tests should cover key frames, inter frames with references, tile layouts, CDF update suppression, resolution changes between FHD and 4K buffer classes, flush, and inner-racing versus non-inner-racing scheduling.

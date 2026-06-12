# Research: sources/linux/drivers/media/platform/ti/omap/omap_vout_vrfb.c

## Purpose
Provides VRFB support for the OMAP video-output driver. It allocates VRFB contexts and shadow buffers, copies user buffers into VRFB memory through DMA interleaved transfers when rotation or mirroring is enabled, and computes cropped offsets for the rotated DSS view.

## Important APIs/data structures
- Public helpers are `omap_vout_setup_vrfb_bufs()`, `omap_vout_release_vrfb()`, `omap_vout_free_vrfb_buffers()`, `omap_vout_vrfb_buffer_setup()`, `omap_vout_prepare_vrfb()`, and `omap_vout_calculate_vrfb_offset()`.
- `struct omap_vout_device` stores `vrfb_context[]`, `smsshado_*` shadow buffer addresses, `smsshado_size`, `vrfb_static_allocation`, pixel-size fields, and `struct vid_vrfb_dma`.
- `struct vid_vrfb_dma` owns the DMA channel, interleaved template, request/transfer status, and completion waitqueue.
- The DMA path uses `struct dma_interleaved_template` with one `data_chunk` to copy lines into VRFB layout with interline gaps.

## Control flow
- `omap_vout_setup_vrfb_bufs()` requests four VRFB contexts, computes a worst-case page-aligned shadow-buffer size rounded to 32-pixel tiles, tries to allocate a DMA interleave channel and template, initializes the waitqueue, and optionally preallocates all VRFB shadow buffers from module parameters.
- `omap_vout_vrfb_buffer_setup()` is called at stream start. If rotation is active it caps the buffer count to four, allocates shadow buffers unless static allocation already did so, detects YUV mode, and calls `omap_vrfb_setup()` for each buffer.
- `omap_vout_prepare_vrfb()` runs from VB2 buffer prepare. For rotated/mirrored output it programs an interleaved DMA copy from the queued DMA-contig buffer to the selected VRFB context, waits for the callback, checks DMA completion status, and replaces `queued_buf_addr[index]` with the physical address of the requested rotated VRFB view.
- `omap_vout_calculate_vrfb_offset()` computes the crop start offset for 0, 90, 180, and 270 degree rotations plus mirroring, accounting for VRFB x/y offsets, virtual bytes per pixel, 2048-pixel screen width, and YUV special handling.
- Release frees VRFB contexts and, if the DMA channel was recorded as allocated, terminates and releases DMA resources.

## Dependencies
Depends on OMAP VRFB APIs (`omap_vrfb_request_ctx()`, `omap_vrfb_setup()`, `omap_vrfb_release_ctx()`), Linux DMAengine interleaved transfers, waitqueues, the V4L2/VB2 DMA-contig buffer address, and `omap_voutlib` page-buffer allocation helpers.

## Integration points
`omap_vout.c` calls setup during video-device creation, buffer setup and prepare during streaming, offset calculation before programming DSS, and release/free during device cleanup. The resulting `queued_buf_addr[]` values are consumed by overlay setup as the physical addresses DSS scans out.

## Risks
`omap_vout_setup_vrfb_bufs()` never sets `req_status` to `DMA_CHAN_ALLOTED` after successful DMA allocation, which makes the release path's status-based cleanup fragile. `omap_vout_prepare_vrfb()` assumes `chan` and `xt` are valid when rotation is enabled; a failed DMA request leaves that assumption risky. Timeout uses `VRFB_TX_TIMEOUT` directly as jiffies, not a time conversion. Offset arithmetic is dense and format-dependent, making crop, YUV, and mirror combinations high-risk for off-by-line errors.

## Test/build signals
Build coverage comes from `CONFIG_VIDEO_OMAP2_VOUT_VRFB` plus DMAengine and OMAP VRFB headers. Runtime signals include successful VRFB context allocation, no DMA prep/submit/timeout errors in logs, rotated and mirrored frames displaying with correct crop origin, and clean release of contexts and statically allocated shadow buffers.

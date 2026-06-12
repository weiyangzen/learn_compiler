# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_multi_if.c

## Purpose
This file implements the stateless H.264 request decoder backend for MediaTek LAT/core hardware, with support for both legacy and extended VSI layouts and a pure single-core fallback. It translates V4L2 controls to firmware parameters, runs LAT parsing/transcoding, queues work to the core stage, and completes capture buffers after core decode.

## Important APIs and Data Structures
- Exported interface: `vdec_h264_slice_multi_if`.
- Entry points: `vdec_h264_slice_init()`, `vdec_h264_slice_decode()`, `vdec_h264_slice_get_param()`, and `vdec_h264_slice_deinit()`.
- Decode function variants: LAT/core legacy, LAT/core extended, single-core legacy, and single-core extended.
- Shared structs: `vdec_h264_slice_lat_dec_param`, `vdec_h264_slice_share_info`, legacy `vdec_h264_slice_vsi`, extended `vdec_h264_slice_vsi_ext`, and instance `vdec_h264_slice_inst`.
- Common H.264 helpers provide control translation, DPB updates, reflists, MV sizing, and start-code detection.

## Control Flow
Initialization creates a LAT/core VPU instance, sets codec and capture type, selects extended or legacy VSI layout based on decoder capability, splits the firmware VSI memory into LAT and core regions, and chooses a decode function based on hardware architecture. LAT decode initializes the message queue, resets on flush, rejects previously detected field bitstreams, dequeues a LAT buffer, copies request metadata, fills control parameters, optionally appends a small CAVLC start-code padding sequence for MT8192/MT8195, handles resolution-change MV allocation, programs LAT buffer addresses, starts LAT firmware, handles inner-racing early core queueing, waits for LAT IRQ, processes firmware end status, updates UBE write pointer, and queues the buffer for core.

Core decode copies LAT-produced H.264 params to the core VSI, gets a capture buffer, sets frame/UBE/error/slice/trans/MV addresses, copies metadata to the destination buffer, refreshes decode reflists using the stored request controls, calls `vpu_dec_core()`, waits for core IRQ, ends core decode, updates UBE read pointer, and calls `cap_to_disp()`. Single-core variants skip the message queue and execute the frame in one VPU transaction.

## Dependencies
The file depends on V4L2 stateless H.264 controls, common H.264 request helpers, MediaTek LAT/core VPU APIs, `vdec_msg_queue`, vb2 DMA-contig, mem2mem metadata copying, device-tree compatible checks for the CAVLC padding workaround, and platform hooks for capture-buffer acquisition and display completion.

## Integration Points
This backend plugs into the decoder framework through `vdec_common_if`. It interacts with `ctx->msg_queue` for LAT/core scheduling, `ctx->picinfo` and `ctx->last_decoded_picinfo` for resolution changes, platform `hw_arch` and `dec_capability` for path selection, and request objects through `lat_buf->src_buf_req` so capture completion can be tied to the source request.

## Risks
Field-coded H.264 is unsupported and permanently flags the instance after detection. Extended and legacy VSI layouts must stay aligned with firmware. Inner-racing queues the LAT buffer before LAT completion, so shared state must be valid before `vpu_dec_end()`. Buffer-full errors return `-EINVAL` and may requeue LAT buffers differently by racing mode. The CAVLC padding function writes into the input bitstream buffer and assumes there is enough writable tailroom. Some error paths complete capture with `cap_to_disp(ctx, !!err, ...)`, so wrong error propagation can expose bad frames.

## Test/Build Signals
Build signals include availability of LAT/core queue APIs, common H.264 helpers, and extended capability macros. Runtime signals include correct path selection for pure single-core versus LAT/core and extended versus legacy firmware, no field-bitstream acceptance, valid start-code detection, successful MV allocation, LAT/core CRC logs, UBE pointer advancement, and correct capture completion. Tests should cover non-racing and inner-racing devices, one-plane and two-plane formats, CAVLC small slices on MT8192/MT8195, buffer-full firmware errors, flush, missing capture buffers, and reference-heavy P/B frames.

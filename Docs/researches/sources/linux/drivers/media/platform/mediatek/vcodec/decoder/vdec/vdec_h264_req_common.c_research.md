# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.c

## Purpose
This file provides shared helpers for MediaTek stateless H.264 request decoders. It converts V4L2 H.264 controls into firmware ABI structures, builds DPB metadata and reference lists, maintains a stable DPB slot map across frames, computes motion-vector buffer sizes, and detects NAL start codes.

## Important APIs and Data Structures
- `mtk_vdec_h264_get_ctrl_ptr()` fetches current request controls from `ctx->ctrl_hdl`.
- `mtk_vdec_h264_fill_dpb_info()` maps active DPB entries to capture-buffer luma/chroma DMA addresses.
- Copy helpers convert SPS, PPS, slice header, scaling matrix, and decode params into MediaTek structs.
- `mtk_vdec_h264_get_ref_list()` converts V4L2-built reference lists to firmware indices and pads unused entries with `0x20`.
- `mtk_vdec_h264_update_dpb()` preserves DPB slot identity by matching picture order counts.
- `mtk_vdec_h264_get_mv_buf_size()` and `mtk_vdec_h264_find_start_code()` support decoder-specific buffer sizing and NAL parsing.

## Control Flow
Decoder backends fetch the relevant V4L2 controls, call the copy helpers to populate their VSI decode-parameter blocks, update the instance DPB with the current decode params, fill DMA addresses for active references, then build reflists using the kernel H.264 helpers. DPB update first disables previous active flags while remembering occupied slots, matches incoming entries against previous slots by top and bottom POC, then inserts unmatched entries into unused slots.

## Dependencies
The file depends on `media/v4l2-h264.h`, mem2mem queue access, vb2 DMA-contig helpers, and MediaTek decoder context structures. It uses `v4l2_ctrl_find()`, `v4l2_m2m_get_vq()`, `vb2_find_buffer()`, and `vb2_dma_contig_plane_dma_addr()`.

## Integration Points
`vdec_h264_req_if.c` and `vdec_h264_req_multi_if.c` use these helpers to avoid duplicating control translation and DPB handling. The functions bridge V4L2 request API controls, vb2 capture buffers, and the firmware-facing H.264 ABI declared in `vdec_h264_req_common.h`.

## Risks
Field decoding is explicitly not supported in reflist conversion, and field parity is ignored. Missing reference buffers are logged but do not abort DPB filling, which may leave stale or zero DMA fields if callers do not clear state. DPB matching by POC follows the Hantro-style approach and assumes active references are distinguishable enough by top/bottom order counts. Start-code detection only recognizes start codes at the buffer beginning.

## Test/Build Signals
Build signals include availability of stateless H.264 control definitions and vb2 DMA-contig APIs. Functional signals are correct reference DMA lookup by timestamp, stable DPB slot reuse across P/B frames, correct one-plane and two-plane chroma address calculation, reflist padding with `0x20`, and correct MV buffer sizing for aligned picture dimensions. Tests should include missing reference timestamps, long-term references, IDR/non-IDR frames, and malformed bitstreams without start codes.

# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_if.c

## Purpose
This file implements a stateless H.264 request decoder backend for MediaTek hardware using a single VPU decode transaction per frame. It translates V4L2 H.264 request controls into a local VSI copy, manages prediction and MV buffers, fetches a capture buffer, starts firmware, and waits for decode completion.

## Important APIs and Data Structures
- Exported interface: `vdec_h264_slice_if`.
- Entry points: `vdec_h264_slice_init()`, `vdec_h264_slice_decode()`, `vdec_h264_slice_get_param()`, and `vdec_h264_slice_deinit()`.
- `struct mtk_h264_dec_slice_param` groups SPS, PPS, scaling matrix, decode params, and DPB DMA info.
- `struct vdec_h264_vsi` carries prediction/MV DMA addresses, decode status, picture/crop data, and current frame parameters.
- `struct vdec_h264_slice_inst` stores the V4L2 context, VPU instance, local VSI, working buffers, current slice params, and persistent DPB.

## Control Flow
Initialization allocates the instance, initializes firmware with `SCP_IPI_VDEC_H264`, copies the firmware VSI into a local context, marks resolution and MV reallocation as needed, and allocates the prediction buffer. Decode handles `bs == NULL` as reset, gets a capture buffer from platform data, copies source metadata to destination, records bitstream and frame-buffer DMA addresses, builds decode parameters via common H.264 helpers, reconstructs the NAL header byte for firmware, reallocates MV buffers on the first or changed resolution, copies the local VSI to firmware memory, starts VPU decode, waits for interrupt, ends decode, and copies remote VSI state back.

## Dependencies
This backend depends on `vdec_h264_req_common.h` helpers, stateless H.264 V4L2 controls, mem2mem metadata copying, vb2 DMA-contig, MediaTek VPU calls, and `mtk_vcodec_wait_for_done_ctx()`. Capture buffers are supplied by `ctx->dev->vdec_pdata->get_cap_buffer()`.

## Integration Points
The interface is selected by the decoder framework for stateless H.264 request decoding on the relevant hardware path. It shares common control conversion with the multi-core H.264 decoder, updates `ctx->picinfo` through `GET_PARAM_PIC_INFO`, and reports DPB/crop information to the higher-level V4L2 decoder driver.

## Risks
The `unused` frame-buffer argument is ignored; the backend always fetches a capture buffer internally. Error paths do not explicitly return the capture buffer to a free list in this file, so ownership relies on higher-layer request/capture handling. `*res_chg` is set from the firmware/local resolution flag but then cleared after MV allocation, which makes format-change signaling subtle. The reconstructed NAL byte assumes IDR versus non-IDR based only on decode flags.

## Test/Build Signals
Build signals include successful linkage against common H.264 helpers and V4L2 stateless controls. Runtime signals are successful control lookup, no invalid-reference logs, correct metadata copy, MV buffer allocation at resolution changes, decode interrupt completion, and stable `vpu_dec_end()` results. Tests should cover IDR and non-IDR frames, P/B references, one-plane and two-plane capture formats, flush/reset, missing controls, missing reference buffers, and resolution changes.

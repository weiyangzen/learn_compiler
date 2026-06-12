# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateless.c

## Purpose
`mtk_vcodec_dec_stateless.c` implements the stateless/request-api decoder policy for newer MediaTek platforms. It defines stateless controls, request handling, dynamic capability-based formats, decode worker behavior, capture completion, media request operations, and stateless platform data.

## Important APIs/Data Structures
- `struct mtk_stateless_control` maps V4L2 control configs to codec fourccs.
- `mtk_stateless_controls` covers H.264, VP8, VP9, HEVC, and AV1 request controls plus profile/level controls.
- `mtk_vdec_worker()` applies request controls, calls `vdec_if_decode()`, completes source buffers and requests, and moves capture buffers to display for non-LAT or VP8 paths.
- `vdec_get_cap_buffer()` and `mtk_vdec_stateless_cap_to_disp()` manage capture buffers.
- `mtk_vcodec_media_ops` implements media-request alloc/free/validate/queue.
- `mtk_vcodec_get_supported_formats()` builds formats from firmware capability bits.
- `mtk_vdec_8183_pdata`, `mtk_lat_sig_core_pdata`, and `mtk_vdec_single_core_pdata` export stateless platform data.

## Control Flow
Open-time params enable required media requests on the OUTPUT queue and populate formats from decoder capabilities. Each OUTPUT buffer must belong to a media request with controls. The worker sets up request controls, refcounts manual completion, decodes the bitstream, completes controls and source buffer, optionally completes capture output, then drops the request reference and finishes the M2M job.

## Dependencies
It depends on vb2 V4L2/DMA-contig, V4L2 events/mem2mem/request controls, media request APIs, decoder PM, and codec interface functions.

## Integration Points
The main decoder probe registers a media controller when pdata uses the stateless API. Common decoder ioctl/queue code delegates controls, worker, vb2 ops, flush, capture-buffer access, and cap-to-display behavior through pdata.

## Risks
Request validation requires exactly one buffer, and the OUTPUT queue requires requests; userspace not following request API will fail. Static global format arrays are populated once from capability bits, so multi-device capability differences would need care.

## Test/Build Signals
V4L2 stateless compliance should validate required controls, media request queueing, exactly-one-buffer requests, supported-format enumeration from capabilities, and correct source/capture/request completion.

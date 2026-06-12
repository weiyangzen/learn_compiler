# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateful.c

## Purpose
`mtk_vcodec_dec_stateful.c` implements the stateful V4L2 decoder policy used by MT8173-style firmware: fixed stateful coded formats, display/free buffer recycling, resolution-change handling, controls, vb2 buffer queueing, and platform data.

## Important APIs/Data Structures
- `mtk_video_formats` advertises H.264, VP8, VP9 coded formats and MT21C capture frames.
- `get_display_buffer()` and `get_free_buffer()` pull display/free frame buffers from the codec interface and complete or recycle capture buffers.
- `mtk_vdec_flush_decoder()`, `mtk_vdec_pic_info_update()`, and `mtk_vdec_queue_res_chg_event()` handle flush and dynamic resolution changes.
- `mtk_vdec_worker()` performs one decode job for normal and empty-flush buffers.
- `vb2ops_vdec_stateful_buf_queue()` handles header parsing and buffer state before scheduling.
- `mtk_vcodec_dec_ctrls_setup()` creates stateful controls including minimum capture buffers and profile controls.
- `mtk_vdec_8173_pdata` exports the stateful platform data.

## Control Flow
Queued OUTPUT buffers can initialize headers and picture info before normal decode. The worker builds bitstream and frame-buffer descriptors, handles empty flush buffers by emitting LAST capture buffer, calls `vdec_if_decode()`, completes source buffers on success/error, drains display/free buffers, and emits source-change events when resolution changes.

## Dependencies
It depends on V4L2 events/mem2mem, vb2 DMA-contig, common decoder code, decoder PM, and codec interface functions.

## Integration Points
The main decoder driver selects `mtk_vdec_8173_pdata` for MT8173. Shared common decoder ops call this file's worker, flush function, controls setup, vb2 ops, and format table through pdata.

## Risks
Capture buffers can be owned by userspace, vb2, or codec reference lists; incorrect `used`, `queued_in_vb2`, or `queued_in_v4l2` handling can lose buffers or break reference frames. Dynamic resolution changes require ordering: decode remaining old frames, flush, then send source-change event.

## Test/Build Signals
Stateful V4L2 decode tests should observe dynamic-resolution events, valid `V4L2_CID_MIN_BUFFERS_FOR_CAPTURE`, LAST buffer on stop, and clean completion/recycling of capture buffers.

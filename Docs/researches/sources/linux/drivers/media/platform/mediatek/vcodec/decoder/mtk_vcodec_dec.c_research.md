# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.c

## Purpose
`mtk_vcodec_dec.c` implements common V4L2 decoder ioctls, format negotiation, vb2 queue helpers, mem2mem scheduling hooks, and default context initialization shared by stateful and stateless MediaTek decoders.

## Important APIs/Data Structures
- `mtk_vdec_find_format()`, `vidioc_try_fmt()`, `vidioc_vdec_s_fmt()`, `vidioc_vdec_g_fmt()`, and enumeration helpers manage output/capture formats.
- `stateful_decoder_cmd()` and `stateless_decoder_cmd()` handle different decoder command semantics.
- `vb2ops_vdec_queue_setup()`, `vb2ops_vdec_buf_prepare()`, `vb2ops_vdec_buf_finish()`, `vb2ops_vdec_buf_init()`, `vb2ops_vdec_start_streaming()`, and `vb2ops_vdec_stop_streaming()` are shared vb2 operations.
- `mtk_vdec_m2m_ops` and `mtk_vdec_ioctl_ops` expose V4L2 mem2mem scheduler and ioctl operations.
- `mtk_vcodec_dec_queue_init()` initializes source and capture vb2 queues.

## Control Flow
Open-time setup calls `mtk_vcodec_dec_set_default_params()`. Userspace sets OUTPUT format to initialize the codec interface, sets CAPTURE format or receives header-derived dimensions, queues buffers, and mem2mem scheduling queues `ctx->decode_work`. Stop streaming drains queued buffers, flushes decoders when needed, updates resolution-change state, and marks remaining capture buffers errored.

## Dependencies
It depends on V4L2 events/mem2mem, vb2 DMA-contig, decoder driver state, codec interface functions (`vdec_if_*`), and decoder PM declarations.

## Integration Points
Stateful/stateless pdata supplies worker, controls, vb2 ops, format tables, flush function, and API mode. The platform driver registers `mtk_vdec_ioctl_ops` and `mtk_vdec_m2m_ops` with the video and mem2mem devices.

## Risks
Stateful and stateless APIs have different restrictions: stateful OUTPUT format cannot change after buffers are allocated, while stateless format setting updates capture resolution from request-driven codec state. Job readiness blocks scheduling during abort, pre-header state, or unresolved resolution change.

## Test/Build Signals
V4L2 compliance should exercise querycap, enum/try/set/get format, frame sizes, selection, request or decoder commands, queue setup, streaming, and abort paths. Runtime signals include decode work being queued and buffers completing through V4L2 mem2mem.

# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_enc.c

## Purpose
`s5p_mfc_enc.c` implements the V4L2 mem2mem encoder side of the Samsung S5P/Exynos MFC driver. It exposes encoder formats, V4L2 ioctls, vb2 queue operations, codec callbacks, and V4L2 controls, then translates queued source/capture buffers and userspace control values into MFC encoder context state.

## Important APIs/Data Structures
- `formats[]` maps supported raw input formats and encoded output formats to MFC codec modes and hardware version masks.
- `controls[]` describes encoder controls for GOP, slices, rate control, H.264, MPEG4/H263, VP8, HEVC, padding, and volatile minimum-buffer reporting.
- `encoder_codec_ops` provides `pre_seq_start`, `post_seq_start`, `pre_frame_start`, and `post_frame_start` hooks used by the common interrupt/state layer.
- `s5p_mfc_enc_ioctl_ops` is the encoder V4L2 ioctl table.
- `s5p_mfc_enc_qops` is the vb2 operation table for queue setup, buffer validation, streaming, and queue insertion.
- Exported accessors `get_enc_codec_ops()`, `get_enc_queue_ops()`, and `get_enc_v4l2_ioctl_ops()` let the core driver bind the encoder implementation.
- `s5p_mfc_enc_ctrls_setup()`, `s5p_mfc_enc_ctrls_delete()`, and `s5p_mfc_enc_init()` initialize the per-context control handler and default formats.

## Control Flow
Format negotiation starts with `vidioc_enum_fmt*`, `vidioc_try_fmt()`, and `vidioc_s_fmt()`. Capture is the encoded bitstream queue; output is the raw source frame queue. Setting capture format opens an MFC instance and records the codec mode, while setting output format stores frame dimensions and calls the hardware ops `enc_calc_src_size`.

Buffer setup flows through `vidioc_reqbufs()`, `s5p_mfc_queue_setup()`, `s5p_mfc_buf_init()`, and `s5p_mfc_buf_prepare()`, which validate plane counts, DMA addresses, and size requirements. `s5p_mfc_buf_queue()` adds buffers to `src_queue` or `dst_queue`, marks a context runnable when `s5p_mfc_ctx_ready()` sees enough state and buffers, then invokes `try_run`.

Encode startup uses `enc_pre_seq_start()` to program the first output bitstream buffer. `enc_post_seq_start()` handles a separately returned sequence header, updates state to running/head-produced, and records DPB/scratch requirements on v6+ hardware. Per-frame flow uses `enc_pre_frame_start()` to program source and destination DMA addresses and `enc_post_frame_start()` to read encoded size/slice type, complete the source and destination vb2 buffers, maintain the reference queue, and clear work when inputs or outputs are exhausted.

Control writes enter `s5p_mfc_enc_s_ctrl()`, convert V4L2 control IDs into `ctx->enc_params`, and adjust ranges for dependent QP controls. The volatile minimum-output-buffer control can wait for sequence completion before returning `ctx->pb_count`.

## Dependencies
This file depends on Linux V4L2, vb2-v4l2, videobuf2 DMA-contig, V4L2 controls/events, and the MFC common/control/interrupt/ops headers. It calls common helpers such as `s5p_mfc_open_mfc_inst()`, `s5p_mfc_cleanup_queue()`, `set_work_bit_irqsave()`, `s5p_mfc_wait_for_done_ctx()`, and the version-specific `s5p_mfc_hw_call()` operations.

## Integration Points
The core MFC device code uses the exported ops accessors when registering the encoder video node. The ops call into `s5p_mfc_opr_v5.c` or `s5p_mfc_opr_v6.c` via `dev->mfc_ops`, so this file is version-neutral at the V4L2 layer. Queue state and `ctx->enc_params` are consumed by the hardware operation files when programming registers. Interrupt completion paths use `encoder_codec_ops` to run the post-sequence and post-frame buffer completion logic.

## Risks
The capture/output naming follows V4L2 mem2mem semantics and is easy to confuse: capture means encoded destination and output means raw source. State transitions are tightly coupled to queue counts and interrupt completions; clearing work bits too early can stall encoding, while failing to move buffers from the reference queue can leak queued buffers. Format support is version-gated, so missing a `versions` bit or size rule can expose unsupported hardware paths. Control conversion covers many codecs and has dependent ranges, making invalid control combinations a regression risk.

## Test/Build Signals
Build coverage requires `VIDEO_SAMSUNG_S5P_MFC` and media mem2mem/vb2 dependencies from the surrounding driver. Runtime validation should exercise V4L2 format enumeration, try/set format on both queues, reqbufs/qbuf/dqbuf/streamon/off, sequence-header modes, EOS handling, and controls for H.264, MPEG4/H263, VP8, and HEVC on the hardware versions that advertise those formats.

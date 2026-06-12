# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_dec.c

## Purpose
`s5p_mfc_dec.c` implements the V4L2 decoder frontend for the Samsung MFC driver. It exposes decoder formats, decoder controls, ioctl handlers, videobuf2 queue operations, buffer queueing, format negotiation, EOS/resolution-change event behavior, and decoder context initialization.

## Important APIs/Data Structures
The main data tables are `formats[]`, mapping V4L2 pixel formats to MFC codec modes, raw/encoded type, plane counts, supported hardware version bits, and flags; and `controls[]`, defining decoder display-delay, MPEG4 loop-filter, slice-interface, and volatile minimum-capture-buffer controls. Important static functions include `find_format()`, `s5p_mfc_ctx_ready()`, V4L2 ioctl handlers (`vidioc_*`), vb2 operations (`s5p_mfc_queue_setup`, `s5p_mfc_buf_init`, `s5p_mfc_start_streaming`, `s5p_mfc_stop_streaming`, `s5p_mfc_buf_queue`), and control callbacks. Exported functions return decoder ops tables and manage decoder controls/default formats.

## Control Flow
Format enumeration filters `formats[]` by output/capture role and hardware version bit. `S_FMT` on OUTPUT selects the compressed codec, clamps CPB/source buffer size, and moves the context to `MFCINST_INIT`; `S_FMT` on CAPTURE selects the raw output format. OUTPUT `REQBUFS` allocates source buffers and opens a firmware instance. CAPTURE `REQBUFS` allocates destination buffers, allocates codec buffers through hardware ops, marks capture buffers mapped, schedules the context if ready, and waits for init-buffer completion.

vb2 setup validates the current state and queue type, chooses plane counts and sizes, and assigns allocation devices. Buffer init stores DMA addresses into `ctx->src_bufs` or `ctx->dst_bufs`. Queueing adds buffers to internal source/destination lists, updates counters/flags, and calls `try_run()`. Streaming start applies controls and schedules ready contexts. Streaming stop aborts active decode if necessary, returns queued buffers with error, and for v6-plus CAPTURE stop can issue a DPB flush. Decoder command STOP either marks the last queued source buffer EOS or enters finishing state immediately.

## Dependencies
The file depends on V4L2 controls/events/ioctls, videobuf2-v4l2 and DMA-contig memory, MFC common state, control lifecycle, interrupt wait helpers, operation callbacks, and PM/clock helpers. Hardware-specific behavior is accessed through `s5p_mfc_hw_call(dev->mfc_ops, ...)`.

## Integration Points
`s5p_mfc.c` uses `get_dec_v4l2_ioctl_ops()` when registering the decoder video device and calls `s5p_mfc_dec_init()`/control setup on decoder open. IRQ completion in `s5p_mfc.c` updates the states and buffers scheduled by this file. Operation backends allocate codec buffers, parse headers, and program decode starts based on context fields populated here. Userspace integrates through V4L2 mem2mem OUTPUT compressed buffers and CAPTURE raw frames.

## Risks
The decoder state machine is strict; ioctl calls in the wrong state return `-EINVAL`, and missed state transitions can deadlock userspace. Buffer sizes and plane counts must match hardware output, especially v12 three-plane YUV formats. EOS handling depends on zero-byte buffers, `V4L2_DEC_CMD_STOP`, and source queue flags. Resolution change transitions queue `V4L2_EVENT_SOURCE_CHANGE` from IRQ-side code, so CAPTURE reallocation must follow V4L2 rules. The visible text contains duplicated `else if`/`return 0` lines, which should be caught by build review if present in active code.

## Test/Build Signals
Signals include successful decoder node querycap, format enumeration filtered by variant, `S_FMT`/`REQBUFS` sequencing, OUTPUT instance open, header parsing to `HEAD_PARSED`, volatile minimum capture buffers returning `pb_count`, CAPTURE init-buffer completion, frame dequeue with timestamps/keyframe flags, EOS event delivery, resolution-change event delivery, streamoff cleanup/DPB flush, and negative tests for unsupported formats or invalid states.

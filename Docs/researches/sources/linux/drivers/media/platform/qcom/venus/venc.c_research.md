# Research: sources/linux/drivers/media/platform/qcom/venus/venc.c

## Purpose
This file implements the Qualcomm Venus V4L2 mem2mem video encoder node. It exposes raw NV12 input and compressed H.264, VP8, HEVC, MPEG-4, and H.263 capture streams, translates V4L2 format/control/streaming requests into Venus HFI sessions, and owns encoder video-device registration, runtime PM, vb2 queue callbacks, and firmware event handling.

## Important APIs/data structures
`venc_formats[]` maps the supported V4L2 pixel formats to Venus format slots and queue types. `venc_ioctl_ops`, `venc_vb2_ops`, `venc_hfi_ops`, `venc_m2m_ops`, and `venc_fops` bind the driver into the V4L2 ioctl, videobuf2, HFI callback, mem2mem scheduler, and file-operation layers. Per-open state is stored in `struct venus_inst`, including selected formats, dimensions, frame rate, encoder state, buffer counts, HFI codec, and `struct venc_controls` populated by `venc_ctrls.c`.

## Control flow
Probe allocates and registers `qcom-venus-encoder`, attaches it to the parent `venus_core`, and enables runtime PM. Open allocates a `venus_inst`, initializes default encoder state, installs controls via `venc_ctrl_init()`, creates a V4L2 mem2mem device/context, creates the HFI session, and attaches the file handle.

Format ioctls validate against `venc_formats[]`, clamp dimensions to firmware limits, align output dimensions, derive bytesperline/sizeimage, and keep capture/output sizes synchronized. Queue setup powers the encoder, initializes the HFI session if needed, reads firmware buffer requirements, and records the final input/output buffer counts. Streaming starts only after both output and capture queues stream on; it reinitializes instance state, acquires the Venus core, applies encoder properties, verifies buffer counts, and starts vb2/HFI streaming. Buffer completion callbacks map HFI input/output completions back to V4L2 queue types, update payloads/timestamps/sequences, and implement drain-to-stopped transitions.

## Dependencies
The file depends on the Venus core and helpers (`core.h`, `helpers.h`, `pm_helpers.h`, `hfi_parser.h`, `hfi_venus_io.h`), V4L2 mem2mem/ioctl/event/control APIs, vb2 DMA-contig memory, platform driver binding, clocks, modules, and runtime PM. It calls numerous HFI helpers such as `hfi_session_set_property()`, `hfi_session_process_buf()`, `venus_helper_session_init()`, and `venus_helper_vb2_start_streaming()`.

## Integration points
The platform driver binds to the `"venus-encoder"` compatible and receives its `venus_core` from the parent device. It registers a V4L2 M2M video node with streaming and MPLANE capabilities, exposes encoder commands for EOS drain/start, reports EOS and control events, and relies on firmware-side scheduling through HFI. Runtime PM uses `core->pm_ops` for encoder power and the shared Venus PM lock.

## Risks
Session lifetime is subtle: queue setup may initialize firmware before stream-on, buffer cleanup releases the session when the last vb2 buffer is destroyed, and error paths must balance runtime PM/core acquisition. Format changes are blocked only while the target queue is busy, so capture/output dimension synchronization must remain consistent. Drain handling depends on an empty input buffer with an EOS flag and a placeholder address. Buffer requirement checks must match firmware counts or streaming can fail late.

## Test/build signals
Build coverage requires `CONFIG_VIDEO_QCOM_VENUS` context with V4L2 mem2mem and vb2 DMA-contig support. Useful runtime signals are successful encoder video-node registration, `VIDIOC_ENUM_FMT` filtering based on codec support, `VIDIOC_S_FMT` alignment behavior, successful `REQBUFS` on both queues, `STREAMON` after both queues are active, valid encoded payload sizes/timestamps, EOS `V4L2_BUF_FLAG_LAST`, and runtime PM suspend/resume without session errors.

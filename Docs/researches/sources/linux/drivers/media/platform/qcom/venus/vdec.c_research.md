# Research: sources/linux/drivers/media/platform/qcom/venus/vdec.c

## Purpose
`vdec.c` implements the V4L2 mem2mem decoder frontend for Qualcomm Venus. It exposes decoder formats, controls, vb2 queues, stream start/stop, dynamic resolution change handling, buffer completion, events, runtime PM integration, and platform-driver registration.

## Important APIs/Data Structures
The file defines `vdec_formats[]` for capture formats (`NV12`, `QC08C`, `QC10C`, `P010`) and compressed output formats (`H264`, `VP8`, `VP9`, `HEVC`, `VC1`, `MPEG4`, `MPEG2`, `H263`, `XVID`). It installs `vdec_ioctl_ops`, `vdec_vb2_ops`, `vdec_hfi_ops`, `vdec_m2m_ops`, `vdec_fops`, and the `qcom_venus_dec_driver` platform driver.

Key state lives in `struct venus_inst`: selected output/capture formats, coded and output dimensions, crop, buffer sizes, stream flags, `codec_state`, sequence numbers, reconfiguration flags, DPB state, bit depth, controls, and runtime PM/core acquisition state.

## Control Flow
Open allocates a `venus_inst`, initializes lists/locks/default decoder state, initializes V4L2 controls, creates a mem2mem device/context, creates an HFI session, and registers the V4L2 file handle. Format ioctls validate against parsed capabilities and helper format support, clamp dimensions, and keep output/capture geometry synchronized.

Queue setup initializes HFI session state if needed, queries input/output buffer requirements, and returns vb2 plane sizes/counts. Output stream-on powers the decoder, acquires a codec core, configures decode properties/work route/output formats/buffer counts, starts HFI streaming, and queues initial compressed buffers. Capture stream-on configures or reconfigures output buffers, reallocates internal buffers, allocates/queues DPB buffers, continues firmware, and marks decoding active.

Buffer completions map HFI buffer type and tag back to V4L2 buffers, set payload/timestamp/sequence/flags, handle EOS and corrupt/drop flags, and complete buffers. Source-change events update resolution, crop, bit depth, min buffer count, codec state, and queue a V4L2 source-change event. Stop paths flush firmware and transition through stopped, seek, drain, DRC, or capture-setup states.

## Dependencies
The file depends on V4L2 ioctl/event/control/mem2mem APIs, videobuf2 DMA-contig, runtime PM, HFI parser capability helpers, Venus helpers, HFI session APIs, and PM helper ops. It also consumes register/version macros for firmware quirks.

## Integration Points
`vdec_probe()` registers the decoder video device and enables autosuspend. `vdec_open()` connects a decoder instance to HFI through `hfi_session_create()` with `vdec_hfi_ops`. `vdec_ctrl_init()` from `vdec_ctrls.c` installs controls. HFI callbacks from `hfi_venus.c` reach `vdec_buf_done()`, `vdec_event_notify()`, and `vdec_flush_done()`. PM helpers power the decoder and scale clocks/bandwidth during streaming.

## Risks
The decoder state machine is complex and sensitive to ordering between output and capture queues, DRC, drain, seek, and streamoff. Backward-compatible source-change handling waits briefly for applications that do not subscribe to events, which can cause surprising `-EINVAL`. Output/DPB format selection around UBWC and 10-bit formats must match firmware requirements. Buffer cleanup triggers session release when the last vb2 buffer is gone, so buffer count imbalance can leak or prematurely tear down sessions. Firmware quirks, especially EOS address behavior, are version-specific.

## Test/Build Signals
Build signals include successful module/platform-driver compilation and V4L2 ioctl/vb2 callback linkage. Runtime signals include `/dev/video*` decoder registration, successful format enumeration, buffer allocation meeting min counts, streamon/streamoff without leaked buffers, decode output with correct timestamps and EOS events, dynamic resolution change events, and clean autosuspend/resume.

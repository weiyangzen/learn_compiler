# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-meta-out.c

## Purpose
`vivid-meta-out.c` implements metadata output support. Userspace queues a small vivid-specific metadata buffer, and the output thread applies its values to video controls.

## Important APIs/Data Structures
Exports include `vivid_meta_out_qops`, `vidioc_enum_fmt_meta_out()`, `vidioc_g_fmt_meta_out()`, and `vivid_meta_out_process()`. The key payload is `struct vivid_meta_out_buf`, containing brightness, contrast, saturation, and hue.

## Control Flow
Queue setup/prepare require webcam mode and one plane sized for `struct vivid_meta_out_buf`. Queued buffers go to `meta_out_active`. Start streaming delegates to `vivid_start_generating_vid_out()` with `meta_out_streaming`; stop delegates to the output stop helper. During output ticks, `vivid_meta_out_process()` reads the payload and updates the corresponding V4L2 controls.

## Dependencies
It depends on videodev2, V4L2 common APIs, Linux UVC include presence, vivid core, output kthread API, and the metadata output header.

## Integration Points
The output kthread calls `vivid_meta_out_process()`. The control pointers updated here are created in `vivid-ctrls.c` and affect capture test pattern generation through normal control callbacks.

## Risks
Payload values are applied with `v4l2_ctrl_s_ctrl()` without local range clamping; the V4L2 control core must reject or clamp invalid values. The header declares `vidioc_s_fmt_meta_out()`, but this file only implements enum/get format, so ioctl tables must not require a missing setter here.

## Test/Build Signals
Build signals include metadata struct/prototype mismatch and missing control pointers. Runtime checks are `V4L2_META_FMT_VIVID` enumeration, queue buffer sizing, metadata output streaming, and visible changes to brightness/contrast/saturation/hue controls.

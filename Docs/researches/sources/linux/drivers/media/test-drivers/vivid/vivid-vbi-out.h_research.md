# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vbi-out.h

## Purpose
`vivid-vbi-out.h` declares VBI output processing, raw/sliced VBI output format ioctl helpers, and the VBI output vb2 queue operations.

## Important APIs/Data Structures
It exports `vivid_sliced_vbi_out_process()`, `vidioc_g_fmt_vbi_out()`, `vidioc_s_fmt_vbi_out()`, sliced VBI get/try/set format helpers, and `extern const struct vb2_ops vivid_vbi_out_qops`.

## Control Flow
The output ioctl table uses the format helpers, vb2 setup uses the queue ops, and the output kthread calls the sliced process helper for loopback data extraction.

## Dependencies
It assumes V4L2/vb2 types and vivid structures are visible from includers.

## Integration Points
Included by VBI output implementation and output/capture kthread code that needs the process prototype.

## Risks
The same process function is also declared in `vivid-vbi-cap.h`, creating duplicate declaration maintenance. Format helper signatures must stay aligned with V4L2 ioctl dispatch.

## Test/Build Signals
Build catches signature mismatch. Runtime signals are VBI output queue and ioctl dispatch working through these declarations.

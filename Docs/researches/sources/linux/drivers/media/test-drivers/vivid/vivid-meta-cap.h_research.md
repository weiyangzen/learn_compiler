# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-meta-cap.h

## Purpose
`vivid-meta-cap.h` defines the vivid UVC metadata capture buffer layout and declares metadata capture queue/ioctl/fill entry points.

## Important APIs/Data Structures
The header defines `VIVID_META_CLOCK_UNIT` and packed `struct vivid_uvc_meta_buf` with `ns`, `sof`, `length`, `flags`, and a 10-byte optional payload area for PTS/STC/SOF data. It declares `vivid_meta_cap_fillbuff()`, `vidioc_enum_fmt_meta_cap()`, `vidioc_g_fmt_meta_cap()`, and `extern const struct vb2_ops vivid_meta_cap_qops`.

## Control Flow
The vb2 queue uses `vivid_meta_cap_qops`; V4L2 ioctl dispatch uses the enum/get format declarations; the capture thread calls the fill function with the start-of-exposure timestamp.

## Dependencies
It requires V4L2/vb2 types and vivid structures from includers. The packed struct uses fixed-width kernel UAPI types.

## Integration Points
Included by `vivid-meta-cap.c` and the capture kthread. Control state from `vivid-ctrls.c` determines optional fields in the buffer.

## Risks
The buffer layout is ABI-facing through `V4L2_META_FMT_UVC`; field size or packing changes would break userspace expectations. The 10-byte payload assumes only PTS(4), STC(4), and SOF(2).

## Test/Build Signals
Build signals include missing vb2/V4L2 type visibility. Runtime signals are exact metadata buffer size and userspace parsing of UVC metadata payloads.

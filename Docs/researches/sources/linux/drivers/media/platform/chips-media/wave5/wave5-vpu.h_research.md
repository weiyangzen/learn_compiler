# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpu.h

## Purpose
This header provides the basic V4L2-facing Wave5 driver types and declarations shared by encoder, decoder, and platform code. It bridges V4L2/vb2 buffer objects to `struct vpu_instance` and declares video-device registration functions.

## Important APIs/Data Structures
The main structures are `struct vpu_src_buffer`, `struct vpu_dst_buffer`, and `struct vpu_format`. `enum vpu_fmt_type` distinguishes coded and raw format tables. Inline helpers convert from `struct v4l2_fh`, `struct file`, `struct v4l2_ctrl`, and `struct vb2_v4l2_buffer` to Wave5 instance or buffer wrappers. `wave5_vpu_both_queues_are_streaming()` checks the mem2mem capture and output vb2 queues for active streaming.

## Control Flow
The header itself has no runtime control flow beyond inline helpers. It is used by implementation files to retrieve per-file encoder/decoder instances, inspect queue streaming state, and call common platform APIs such as `wave5_vpu_wait_interrupt()`, `wave5_vpu_dec_register_device()`, and `wave5_vpu_enc_register_device()`.

## Dependencies
It includes V4L2 controls, ioctl, events, file handles, vb2 V4L2, vb2 DMA-contig, vb2 vmalloc, and the Wave5 config/API headers. Because `struct vpu_instance` is defined in `wave5-vpuapi.h`, these inline helpers depend on the shared API structure layout.

## Integration Points
Encoder and decoder source files use this header for format table types, file-to-instance conversion, queue streaming checks, and registration prototypes. `wave5-vpu.c` uses the registration declarations to expose video nodes during platform probe.

## Risks
The inline container conversions assume the embedded object layout in `struct vpu_instance`, `struct vpu_src_buffer`, and `struct vpu_dst_buffer` remains stable. `wave5_vpu_both_queues_are_streaming()` hard-codes multi-planar capture/output queue types, matching this driver but not single-planar variants.

## Test/Build Signals
The main signal is compile success across encoder, decoder, and platform files. Runtime behavior indirectly validates the helpers when file operations retrieve the right instance and streamon/encoder-command paths correctly detect both queues streaming.

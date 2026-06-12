# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpu-dec.c

## Purpose
`wave5-vpu-dec.c` is the V4L2 mem2mem decoder front end for the Wave5 VPU. It exposes the decoder video device, negotiates formats, manages vb2 queues, feeds compressed bitstream into the firmware ring buffer, registers capture framebuffers, handles dynamic resolution changes and EOS, and coordinates decode jobs with the hardware backend.

## Important APIs/data structures
The public entry points are `wave5_vpu_dec_register_device()` and `wave5_vpu_dec_unregister_device()`. Internal operation tables include `wave5_vpu_dec_ioctl_ops`, `wave5_vpu_dec_vb2_ops`, `wave5_vpu_dec_m2m_ops`, `wave5_vpu_dec_fops`, and `wave5_vpu_dec_inst_ops`. The decoder format table supports compressed HEVC/H264 output-queue formats and raw capture formats including YUV420, NV12/NV21, YUV422P, NV16/NV61, and multi-planar variants. The file operates heavily on `struct vpu_instance`, `struct dec_info`, `struct dec_initial_info`, `struct dec_output_info`, `struct vpu_src_buffer`, `struct vpu_dst_buffer`, V4L2 mem2mem contexts, and vb2 queues.

## Control flow
Open allocates a decoder instance, V4L2 file handle, mem2mem context, controls, default formats, IRQ FIFO, instance ID, optional SRAM, and adds the instance to the device list. Output stream start allocates the bitstream ring buffer and opens a firmware decoder instance. Device-run first fills the ring buffer from queued OUTPUT buffers, then advances the instance state machine: `OPEN` initializes sequence parsing, `INIT_SEQ` prepares/registers framebuffers and transitions to `PIC_RUN`, and `PIC_RUN` starts frame decoding.

Interrupt/thread completion calls `wave5_vpu_dec_finish_decode()`, which queries output info, accounts consumed source bytes, completes displayed capture buffers, handles sequence-change or end-of-stream display indexes, queues V4L2 source-change/EOS events, and finishes jobs when firmware queues drain. Streamoff paths flush source/capture queues, reset display flags, drain pending output info, flush the firmware instance, reset ring pointers, and handle reallocation state.

## Dependencies
The file depends on `wave5-helper.h`, Linux runtime PM, V4L2 ioctl/mem2mem/event/control APIs, vb2 DMA-contig queues, and hardware/API functions declared through the Wave5 headers. It relies on helper functions for format lookup/update, common queue initialization, buffer returns, release, and FIFO allocation.

## Integration points
This file integrates userspace V4L2 decoder operations with backend firmware commands from `wave5-hw.c` through API wrappers such as decoder open, init sequence, register framebuffers, start one frame, get output info, flush, close, update bitstream buffer, and display flag commands. It registers a `VFL_TYPE_VIDEO` mem2mem device named `C&M Wave5 VPU decoder` and shares the parent `vpu_device` locks and V4L2 device.

## Risks
The state machine is concurrency-sensitive because IOCTLs, queue callbacks, mem2mem scheduling, runtime PM, and IRQ completion can interleave. Dynamic resolution changes require userspace to reallocate capture buffers after source-change events. Ring-buffer accounting must correctly handle wraparound and partial source-buffer consumption. The code has product-specific bit-depth restrictions, requires enough capture buffers for FBC plus display, and uses retry logic for firmware queueing failures. Streamoff loops drain command/report queues and must avoid hanging if firmware stops returning output info.

## Test/build signals
Build signals include successful registration against V4L2, vb2, mem2mem, helper, and hardware symbols. Runtime validation should cover format enumeration/try/set, open/release cycles, output-only sequence init before capture streaming, dynamic resolution change events, EOS/drain behavior, streamoff on both queues, H264 and HEVC decode, unsupported bit-depth rejection, capture buffer count control updates, and clean runtime PM balancing.

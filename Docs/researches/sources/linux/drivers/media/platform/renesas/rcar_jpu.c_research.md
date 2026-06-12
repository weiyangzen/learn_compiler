# Research: sources/linux/drivers/media/platform/renesas/rcar_jpu.c

## Purpose

`rcar_jpu.c` implements the Renesas R-Car JPEG Processing Unit V4L2 mem2mem driver. It exposes separate encoder and decoder video nodes that convert between JPEG buffers and NV12/NV16-style multi-planar YUV buffers.

## Important APIs/Data Structures

- `struct jpu` holds device-wide state: MMIO base, IRQ, clock, V4L2 device, mem2mem scheduler, encoder/decoder video devices, current context, locks, and open reference count.
- `struct jpu_ctx` stores per-filehandle encoder/decoder mode, queue formats, compression quality, control handler, and mem2mem context.
- `struct jpu_fmt`, `struct jpu_q_data`, `struct jpu_buffer`, and `struct jpeg_buffer` describe supported formats, queue state, per-buffer JPEG metadata, and the lightweight parser cursor.
- `jpu_ioctl_ops`, `jpu_qops`, `jpu_fops`, and `jpu_m2m_ops` are the major V4L2 entry points.

## Control Flow

Probe maps registers, requests the IRQ, gets the clock, registers V4L2 and mem2mem devices, pre-generates JPEG headers for all supported quality levels, then registers encoder and decoder video nodes. Opening either node sets `ctx->encoder` from the opened video device, enables the clock on first open, resets hardware, initializes controls, and creates source/capture queues.

Format negotiation chooses defaults based on encode versus decode direction. JPEG output for decoding is parsed in `jpu_buf_queue()` to validate SOF0, image size, and subsampling. STREAMON checks source and destination dimensions match after alignment. `jpu_device_run()` waits for reset, records the current context, programs encoder or decoder registers and DMA addresses, loads quantization/Huffman tables for encoding, then starts the hardware. `jpu_irq_handler()` clears interrupts, handles transfer completion and errors, sets JPEG payload size for encoded output, propagates timestamps/flags, completes buffers, and finishes the mem2mem job.

## Dependencies

This file depends on V4L2 mem2mem, videobuf2 DMA-contig, JPEG marker definitions, unaligned big-endian helpers, clocks, platform IRQ/MMIO helpers, and OF matching for R-Car Gen2 JPU compatibles.

## Integration Points

Userspace sees two V4L2 mem2mem video devices, one encoder and one decoder, with standard streaming ioctls and `V4L2_CID_JPEG_COMPRESSION_QUALITY`. The driver integrates with the platform bus through `module_platform_driver()` and with the media stack through V4L2 registration and vb2 queue callbacks.

## Risks

JPEG header parsing is intentionally minimal; unsupported or malformed JPEGs are rejected, but assumptions around baseline YCbCr, EOI presence, and subsampling directly affect decode safety. Encoder completion must add the driver-generated header size to the hardware byte count. Error and reset paths remove both current buffers, so they rely on mem2mem scheduling invariants. Clock enablement is reference-counted by open contexts, making suspend/resume correctness dependent on `ref_count`.

## Test/Build Signals

Build signals are successful compilation with V4L2 mem2mem, JPEG helpers, and vb2 DMA-contig support. Runtime signals include registration of encoder and decoder `/dev/video*` nodes, successful reset completion before jobs, STREAMON rejection of mismatched dimensions, decode rejection of corrupted JPEG buffers, correct JPEG header insertion on encode, and IRQs that report transfer completion rather than decode errors.

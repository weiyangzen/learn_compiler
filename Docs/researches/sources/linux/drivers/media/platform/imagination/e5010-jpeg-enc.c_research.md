# Research: sources/linux/drivers/media/platform/imagination/e5010-jpeg-enc.c

## Purpose
This file implements the Imagination E5010 JPEG encoder V4L2 mem2mem driver. It exposes raw semiplanar NV12/NV21/NV16/NV61 input formats, JPEG capture output, crop selection, JPEG quality control, software JPEG header generation, hardware programming, IRQ completion, platform probe/remove, and runtime/system PM.

## Important APIs/Data Structures
Important driver structures come from `e5010-jpeg-enc.h`: `struct e5010_dev`, `struct e5010_context`, `struct e5010_q_data`, `struct e5010_fmt`, and `struct e5010_buffer`. The static `e5010_formats` table defines supported output/capture formats, plane counts, chroma subsampling/order, and frame-size constraints. Important functions include `calculate_qp_tables()`, `update_qp_tables()`, format and selection ioctls, `queue_init()`, `e5010_open()`, `e5010_release()`, JPEG header writers, `e5010_irq()`, `e5010_init_device()`, `e5010_probe()`, vb2 queue operations, `e5010_encoder_cmd()`, `e5010_device_run()`, and PM callbacks.

## Control Flow
Probe allocates the device, registers V4L2 and mem2mem objects, maps `core` and `mmu` resources, requests IRQ, gets the clock, enables runtime PM, and registers the video node. Open allocates a context, creates source/capture queues, sets up JPEG quality control, and installs default NV12-to-JPEG formats. Userspace negotiates formats and optional crop; streamon powers the device and initializes hardware. Mem2mem scheduling invokes `e5010_device_run()`, which locks hardware, chooses queued buffers, copies metadata, updates QP tables when context or quality changed, programs input/output DMA addresses with crop offsets, sets dimensions/stride/subsampling/chroma order/output max size, and starts encoding. IRQ handling detects picture-done or output-address errors, clears interrupts, removes buffers, marks payload/state, queues EOS when draining completes, and finishes the job. `buf_finish` writes the JPEG marker/frame/scan headers into the capture buffer before userspace receives it.

## Dependencies
The file depends on Linux clocks, DMA, interrupts, platform devices, runtime PM, V4L2 mem2mem/ioctl/control/event/JPEG helpers, vb2 DMA-contig, and the local hardware wrapper. JPEG header generation uses V4L2 reference Huffman and quantization tables plus zig-zag order.

## Integration Points
`Kconfig` and `Makefile` build this file with `e5010-jpeg-enc-hw.c`. The OF compatible is `img,e5010-jpeg-enc`. The hardware wrapper handles MMIO details, while V4L2 mem2mem provides scheduling, queue state, encoder commands, EOS events, and buffer lifecycle.

## Risks
The QP table calculation calls `clamp(val, 1, 255)` without assigning the returned value, so computed values may not actually be clamped before storing to `u8`. Crop adjustment logic is delicate and should be tested at bounds and with GE/LE flags. Header writing assumes `HEADER_SIZE` is sufficient and that capture buffers are CPU-mappable with `vb2_plane_vaddr()`. Error IRQ and picture-done IRQ can both be observed; buffer removal/completion must avoid double handling. `e5010_start_streaming()` powers the device per queue, so paired queue streamon/streamoff ordering should be checked against runtime PM reference counts.

## Test/Build Signals
Build signals include successful module build with `CONFIG_VIDEO_E5010_JPEG_ENC`. Runtime tests should cover format enumeration, NV12/NV21/NV16/NV61 single- and multi-planar input, JPEG output payload including valid SOI/SOF/DHT/DQT/SOS/EOI behavior as produced by hardware plus header writer, quality-control updates, crop selection, encoder stop/start EOS events, output-too-small error path, runtime PM suspend/resume, and repeated context switches that force QP table reloads.

# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.c

## Purpose
This file implements the Samsung S5P/Exynos JPEG V4L2 mem2mem codec driver. It owns encoder and decoder video nodes, format negotiation, JPEG header parsing, controls, queue operations, variant-specific device-run callbacks, IRQ completion, runtime PM, and platform probe/remove.

## Important APIs/Data Structures
Important data includes `sjpeg_formats[]`, quantization/Huffman tables, subsampling downgrade tables, `struct s5p_jpeg`, `struct s5p_jpeg_variant`, `struct s5p_jpeg_ctx`, `struct s5p_jpeg_q_data`, and `struct s5p_jpeg_buffer`. Key callbacks include `s5p_jpeg_open()`, `s5p_jpeg_s_fmt()`, `s5p_jpeg_buf_queue()`, `s5p_jpeg_device_run()`, `exynos4_jpeg_device_run()`, `exynos3250_jpeg_device_run()`, and the three IRQ handlers.

## Control Flow
Probe selects variant data from Device Tree, maps registers, requests the variant IRQ handler, gets clocks, registers V4L2 and mem2mem devices, and creates encoder/decoder video nodes. Open creates a per-file context with encode or decode defaults. Format ioctls validate direction, variant flags, alignment, sizes, subsampling, crop/compose, and JPEG/raw queue data. Decode output QBUF parses the JPEG header, may raise a source-change event, and updates capture queue data. Mem2mem `device_run()` programs the selected hardware family and starts a job; IRQ handlers remove buffers, set payload for encoded output, report success/error, update decoded subsampling, and finish the job.

## Dependencies
It depends on V4L2 mem2mem, vb2 DMA-contig, media JPEG marker definitions, runtime PM, clocks, platform resources, `jpeg-core.h`, `jpeg-regs.h`, and the three hardware helper headers.

## Integration Points
Variant records bind compatible strings to hardware helpers, clock names, format family flags, IRQ handlers, and mem2mem ops. Hardware helpers translate core queue/control state into registers. Userspace integrates through two M2M video nodes, events, controls, and standard V4L2 ioctls.

## Risks
JPEG header parsing is bounded but drives decode dimensions, subsampling, and resolution-change state. Hardware families have many format/subsampling quirks, including Exynos4 downgrade rules, odd-width YUV420 handling, Exynos3250 downscale restrictions, and Huffman-table reinitialization differences. Queue state permits only one decode buffer because parsed header state is stored in the context.

## Test/Build Signals
Build requires `CONFIG_VIDEO_SAMSUNG_S5P_JPEG` and all helper objects. Runtime signals include encoder/decoder node registration, PM clock enable/disable, successful header parse, source-change events on resolution changes, completed mem2mem encode/decode jobs, correct payload sizes, and error paths for stream/timer/format interrupts.

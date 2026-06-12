# Research: sources/linux/drivers/gpu/ipu-v3/ipu-image-convert.c

## Purpose
This file implements asynchronous queued image conversion on top of IPUv3 IC, IDMAC, CPMEM, and optional IRT rotation channels. It supports scaling, colorspace conversion, tiling around the IC 1024x1024 output limit, planar/packed V4L2 formats, flips/rotations, double buffering when possible, EOF IRQ-driven progression, and abort/unprepare lifecycles.

## Important APIs/Data Structures
- `struct ipu_image_pixfmt` describes supported V4L2 formats, bpp, chroma decimation, planar state, U/V swap, and packed UV layout.
- `struct ipu_image_tile` stores per-tile dimensions, position, size, stride, rotation stride, and Y/U/V offsets.
- `struct ipu_image_convert_ctx` holds one prepared conversion: source/destination image descriptors, CSC, rotation, resize coefficients, tile map, intermediate rotation buffers, queue state, double-buffer flag, abort completion, and callback.
- `struct ipu_image_convert_chan` owns one IC task's channels, EOF IRQs, current run, context list, pending queue, done queue, and IRQ spinlock.
- Public APIs include `ipu_image_convert_adjust()`, `ipu_image_convert_verify()`, `ipu_image_convert_prepare()`, `ipu_image_convert_queue()`, `ipu_image_convert_abort()`, `ipu_image_convert_unprepare()`, `ipu_image_convert()`, `ipu_image_convert_init()`, and `ipu_image_convert_exit()`.

## Control Flow
Preparation validates input/output images, computes global downsize/resize coefficients, selects tile rows/columns, maps output tiles under rotation/flip, finds aligned seams, computes tile sizes and offsets, computes per-tile resize coefficients, builds IC CSC parameters, decides whether double buffering is safe, allocates intermediate DMA buffers for IRT rotations, adds the context to the channel, and lazily acquires IPU resources for the first context on that channel.

Queueing adds a run to the pending queue and starts it immediately if no run is active. `convert_start()` programs IC resize/CSC, initializes source/output and optional rotation IDMAC channels via CPMEM, links IC output to rotation input for IRT modes, enables IC/channels, marks buffers ready, and dumps debug state. EOF IRQs accumulate a mask; when all required EOFs for a tile arrive, `do_tile_complete()` either finishes the run, starts/reprograms the next tile, or advances double-buffered buffer pointers. A threaded bottom half drains the done queue and calls the completion callback. Abort moves pending runs to done, waits for active completion, and force-stops after timeout.

## Dependencies
The file depends on Linux IRQ, DMA mapping, math, list, completion, spinlock, and V4L2 format infrastructure, plus `<video/imx-ipu-image-convert.h>` and `ipu-prv.h`. It calls common IDMAC/FSU APIs, CPMEM setters, IC task APIs, CSC calculation, pixel-format colorspace helpers, and IPU IRQ mapping.

## Integration Points
`ipu-common.c` initializes this subsystem as an IPU submodule. Clients prepare contexts and queue runs through the exported API. The implementation uses IC tasks `IC_TASK_VIEWFINDER` and `IC_TASK_POST_PROCESSOR`, IDMAC channels from `image_convert_dma_chan[]`, EOF IRQs from the IPU irqdomain, and CPMEM descriptors for every tile.

## Risks
- Tile seam and alignment logic is complex; planar formats, chroma decimation, flips, and IRT block sizes all affect valid offsets.
- Double buffering is intentionally disabled for planar formats or uneven tile coefficients/sizes because CPMEM has shared UV offsets.
- `convert_start()` and tile completion run under queue/IRQ synchronization; errors can leave hardware active unless unwind paths call `convert_stop()`.
- Abort waits up to 10 seconds before force-stopping, which can delay teardown if EOF interrupts are lost.
- The format table is finite; unsupported formats are rejected or adjusted to RGB24 by the adjust path.
- Resource acquisition is shared per IC task and released only when the last context is unprepared.

## Test/Build Signals
Build coverage comes from `ipu-image-convert.o`. Runtime validation should include single-tile and multi-tile scaling, planar and packed formats, RGB/YUV CSC, 90-degree rotation with intermediate buffers, flips without rotation, queued multiple runs, abort while pending and active, EOF IRQ delivery, and callback status values. Useful debug signals include tile logs, CPMEM dumps, and absence of offset/alignment errors.

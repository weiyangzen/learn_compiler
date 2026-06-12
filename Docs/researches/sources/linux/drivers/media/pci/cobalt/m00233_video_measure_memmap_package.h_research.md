# Research: sources/linux/drivers/media/pci/cobalt/m00233_video_measure_memmap_package.h

## Purpose
Defines the FPGA video-measure register map used to measure input video timing and detect timing changes.

## Important APIs/Data Structures
`struct m00233_video_measure_regmap` exposes IRQ status, vertical and horizontal timing counters, control, IRQ trigger mask, hsync timeout, and status registers. Macros define offsets and bit masks for timing IRQs, control polarity/enable/interrupt/update bits, and status bits such as hsync timeout and init done.

## Control Flow
No executable flow exists. `cobalt-v4l2.c` enables measurement, programs timeout and trigger registers, and `cobalt-irq.c` reads/clears IRQ status while stabilizing frames.

## Dependencies
Depends on `uint32_t` availability from kernel include context and exact FPGA register layout.

## Integration Points
Addressed through `COBALT_CVI_VMR(cobalt, channel)` in `cobalt-driver.h`. Used by streaming start, IRQ lock detection, and input diagnostic logging.

## Risks
Register struct layout must match hardware offsets exactly. Any endian or packing mismatch would corrupt MMIO access. Timing thresholds are interpreted by other files and must stay aligned with V4L2 DV timing fields.

## Test/Build Signals
Build validates macro names referenced in Cobalt V4L2/IRQ code. Runtime signals include correct measured width/height in log status and stable transition from freewheel to locked video.

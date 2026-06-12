# Research: sources/linux/drivers/video/fbdev/nvidia/nv_accel.c

## Purpose
`nv_accel.c` provides 2D acceleration for `nvidiafb`. It programs the NVIDIA DMA command buffer and exposes accelerated fbdev operations for synchronization, rectangle fill, area copy, and monochrome image expansion, with software fallback after detected lockups.

## Important APIs/Data Structures
The exported entry points are `NVResetGraphics()`, `nvidiafb_sync()`, `nvidiafb_copyarea()`, `nvidiafb_fillrect()`, and `nvidiafb_imageblit()`. It relies on `struct nvidia_par` fields for framebuffer base, DMA ring offsets, FIFO registers, current ROP, and lockup state. `nv_dma.h` supplies object/register tags such as `SURFACE_FORMAT`, `BLIT_POINT_SRC`, and `RECT_EXPAND_TWO_COLOR_*`; `nv_local.h` supplies `NVDmaStart`, `NVDmaNext`, `WRITE_PUT`, and `READ_GET`.

## Control Flow
`NVResetGraphics()` places a DMA push buffer at the end of usable VRAM, initializes object handles, sets ring indices, chooses surface/pattern/rect/line formats from current bpp, sets copy ROP and clipping, then kicks the FIFO. Each accelerated operation checks `info->state` and `par->lockup`, emits method/data pairs into the DMA buffer, and calls `NVDmaKickoff()`. `NVDmaWait()` manages ring space, inserts a jump/noop sequence around the hardware race documented by `SKIPS`, and trips safe mode on timeout. `nvidiafb_sync()` waits for DMA GET to catch PUT and for PGRAPH idle.

## Dependencies
The file depends on fbdev structs, cfb software helpers, watchdog touch support, NVIDIA register definitions, and MMIO access macros. It assumes `NVLoadStateExt()` and mode setup have already configured PFIFO/PGRAPH/PRAMIN contexts.

## Integration Points
`nvidia.c` installs these functions in `nvidia_fb_ops`, calls `NVResetGraphics()` after mode programming, and uses `nvidiafb_sync()` for fbdev synchronization. Software fallbacks call generic `cfb_*` helpers when acceleration is unavailable or unsafe.

## Risks
Several waits use very large busy loops and can still stall CPUs until timeout. DMA ring arithmetic is sensitive to the `SKIPS` workaround and to hardware GET/PUT behavior. On lockup, the code switches `pixmap.scan_align` to 1 and uses software fallback, changing rendering behavior after failure. Monochrome expansion reverses bit order on little-endian systems, so data layout mistakes would corrupt glyphs.

## Test/Build Signals
Build requires the base NVIDIA fbdev objects and cfb helpers. Runtime signals include `nvidiafb: DMA Flush lockup`, `nvidiafb: DMA Sync lockup`, `DMA Get lockup`, and `DMA Wait Lockup`. Functional tests should exercise console scroll/copy, fills with copy and invert ROPs, 1 bpp text glyph imageblits, mode switches that call `NVResetGraphics()`, and software fallback after forcing `par->lockup`.

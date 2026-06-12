# Research: sources/linux/drivers/video/fbdev/pxa168fb.c

## Purpose
`pxa168fb.c` implements the Marvell PXA168/PXA910 LCD controller fbdev driver. It configures pixel format, LCD timing, DMA source addresses, panel control, palette SRAM, blanking, panning, interrupts, and platform-driver probe/remove around platform-provided display modes.

## Important APIs/Data Structures
- `struct pxa168fb_info` and `struct pxa168fb_mach_info` come from `<video/pxa168fb.h>` and hold runtime state and board/platform configuration.
- Local register definitions are imported from `"pxa168fb.h"`.
- `determine_best_pix_fmt()` and `set_pix_fmt()` translate `fb_var_screeninfo` bitfields into local `PIX_FMT_*` values and canonical fb bitfields.
- `pxa168fb_ops` provides default I/O-memory fb operations plus `.fb_check_var`, `.fb_set_par`, `.fb_setcolreg`, `.fb_blank`, and `.fb_pan_display`.
- DMA-related helpers configure `LCD_SPU_DMA_CTRL0`, `LCD_SPU_DMA_CTRL1`, `LCD_CFG_GRA_START_ADDR0`, and pitch/size registers.

## Control Flow
- `pxa168fb_probe()` requires platform data, `LCDCLK`, one memory resource, and one IRQ. It allocates `fb_info`, maps registers, allocates write-combined framebuffer memory, initializes a mode from platform data, enables the clock, programs registers, allocates a cmap, requests the IRQ, enables graphics frame interrupt, registers fbdev, and stores driver data.
- `set_mode()` seeds `fb_var_screeninfo` from the selected platform `fb_videomode` and pixel format, optionally stretching virtual Y to consume available framebuffer memory.
- `pxa168fb_init_mode()` chooses the best mode from the modelist and computes pixclock from default refresh and total geometry.
- `pxa168fb_check_var()` normalizes pixel format, checks offset/virtual bounds, enforces 2048 total horizontal/vertical timing limits, and rejects modes that exceed allocated framebuffer memory.
- `pxa168fb_set_par()` sets visual type, line length, disables panel output, writes active area/timing/clock/DMA/pitch/porch registers, configures dumb-panel control, and reenables output.
- `pxa168fb_setcolreg()` updates pseudo-palette entries for truecolor and writes palette SRAM for pseudocolor.
- `pxa168fb_blank()` toggles the blank flag and rewrites dumb-panel control; `pxa168fb_pan_display()` updates the DMA start address.
- `pxa168fb_remove()` disables graphics DMA, unregisters fbdev, disables interrupt, frees cmap/framebuffer memory, disables the clock, and releases `fb_info`.

## Dependencies
- Linux fbdev core, platform devices/resources, DMA write-combined allocation, clocks, IRQs, and MMIO accessors.
- Platform data from `<video/pxa168fb.h>` supplies modes, pixel format, panel pin/swap/invert settings, active flag, and framebuffer id.
- Local `"pxa168fb.h"` supplies register offsets and bitfield macros.

## Integration Points
- Registers as a platform driver named `pxa168-fb`.
- Consumes board/platform data rather than device tree in this source.
- Exposes framebuffer memory allocated by `dma_alloc_wc()` and uses `FB_DEFAULT_IOMEM_OPS`.
- Shares register definitions with `pxa168fb.h` and standard fb modelist helpers.

## Risks
- Probe fails without platform data; there is no OF fallback in this file.
- `clk_prepare_enable()` return value is ignored in probe.
- IRQ handler checks `GRA_FRAME_IRQ0_ENA_MASK` against `SPU_IRQ_ISR`; naming suggests enable/status macro overlap should be reviewed.
- `pxa168fb_remove()` passes `info->fix.smem_start` as the DMA handle to `dma_free_wc()` rather than the typed `fbi->fb_start_dma`, relying on prior assignment.
- Hardware supports many register fields that this driver leaves at defaults or hard-coded values.
- The 2048 total timing limits and default framebuffer size constrain accepted modes.

## Test/Build Signals
- Build requires `<video/pxa168fb.h>` definitions for `pxa168fb_info`, `pxa168fb_mach_info`, `PIX_FMT_*`, and `DEFAULT_FB_SIZE`.
- Probe-test signals are successful clock/resource/IRQ acquisition, valid framebuffer registration, and no leaks through each `failed_*` path.
- Functional tests should cover RGB/BGR 565, 1555, packed/unpacked 888, RGBA/BGRA888, and pseudocolor palette writes.
- Runtime checks include panning by changing `xoffset/yoffset`, blank/unblank dumb mode changes, IRQ acknowledgement, and mode rejection for oversize virtual buffers or timing totals.

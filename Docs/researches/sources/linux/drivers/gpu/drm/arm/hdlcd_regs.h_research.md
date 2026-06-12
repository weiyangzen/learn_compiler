# Research: sources/linux/drivers/gpu/drm/arm/hdlcd_regs.h

## Purpose
Defines ARM HDLCD register offsets, bit masks, product ID fields, interrupt bits, bus options, pixel-format controls, and maximum resolution limits.

## Important APIs/Data Structures
- Register offsets such as `HDLCD_REG_FB_BASE`, timing registers, `HDLCD_REG_COMMAND`, and RGB select registers.
- Product/version masks: `HDLCD_PRODUCT_ID`, `HDLCD_PRODUCT_MASK`, major/minor masks.
- Interrupt bits for DMA end, bus error, vblank, and underrun.
- Bus and pixel-format macros including `HDLCD_BUS_BURST_16`, `HDLCD_BUS_MAX_OUTSTAND`, and bytes-per-pixel mask.
- Resolution caps `HDLCD_MAX_XRES` and `HDLCD_MAX_YRES`.

## Control Flow
There is no executable flow. The values are consumed by probe, IRQ handling, CRTC mode programming, plane updates, and pixel format setup.

## Dependencies
- Used with the inline MMIO helpers from `hdlcd_drv.h`.
- Tightly coupled to HDLCD hardware documentation and the register programming sequences in `hdlcd_crtc.c` and `hdlcd_drv.c`.

## Integration Points
- Product ID masks gate driver probe.
- Interrupt masks are used both for vblank enable/disable and debug interrupt counting.
- Maximum resolution bounds drive mode config and plane source-height validation.

## Risks
- Incorrect offsets or masks would silently program the wrong hardware registers.
- `HDLCD_DEBUG_INT_MASK` intentionally omits vblank and is used only in debug IRQ setup, so changing it can affect normal vblank behavior.
- Resolution constants constrain userspace-visible mode limits.

## Test/Build Signals
- Build signals are primarily macro reference consistency.
- Runtime signals include correct product detection, timing programming, interrupt acknowledgment, and framebuffer scanout.

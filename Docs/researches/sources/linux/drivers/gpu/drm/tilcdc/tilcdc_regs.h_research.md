# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_regs.h

## Purpose
Defines LCDC register offsets, status/control bit masks, and inline MMIO access helpers for the tilcdc driver.

## Important APIs/Data Structures
Constants cover status bits, DMA control, raster control, timing fields, interrupt registers, clock/reset registers, and frame buffer base/ceiling registers. Inline helpers are `tilcdc_write`, `tilcdc_write64`, `tilcdc_read`, `tilcdc_write_mask`, `tilcdc_set`, `tilcdc_clear`, `tilcdc_irqstatus_reg`, `tilcdc_read_irqstatus`, and `tilcdc_clear_irqstatus`.

## Control Flow
Runtime code uses these helpers to read/write MMIO via `priv->mmio`. IRQ status register selection differs by LCDC revision: rev2 uses `LCDC_MASKED_STAT_REG`, rev1 uses `LCDC_STAT_REG`.

## Dependencies
Includes Linux bit operations and tilcdc private state. `tilcdc_write64` conditionally uses `iowrite64` or a forced 64-bit write sequence.

## Integration Points
Used heavily by CRTC, driver debugfs, and IRQ handling.

## Risks
Wrong register constants can break hardware programming. The fallback 64-bit write is architecture-sensitive and intended to avoid torn DMA base/ceiling updates. Revision-specific IRQ handling must stay correct.

## Test/Build Signals
Build validates helper types. Runtime signs are correct register dumps, stable scanout DMA updates, and working rev1/rev2 IRQ handling.

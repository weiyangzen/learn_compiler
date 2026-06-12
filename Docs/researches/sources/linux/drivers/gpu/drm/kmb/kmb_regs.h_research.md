# Research: sources/linux/drivers/gpu/drm/kmb/kmb_regs.h

## Purpose
This header is the Keem Bay LCD and MIPI register map. It supplies offsets, bit masks, and helper macros for the display controller, layer DMA, output formatting, MIPI high-speed transmitter, DPHY, MSS syscon, and QoS registers.

## Important APIs/Data Structures
Important macro groups include `LCD_CONTROL` bits, interrupt status/enable/clear bits, per-layer config and DMA macros, CSC register macros, output timing and format registers, DMA state registers, MIPI TX frame generator macros, MIPI IRQ masks, DPHY test/PLL helpers, and MSS clock/reset syscon offsets.

## Control Flow
The file has no runtime flow. Driver code combines these macros into MMIO reads/writes through helpers from `kmb_drv.h` and `kmb_dsi.h`.

## Dependencies
It depends on `BIT()` and on caller-provided `kmb_write_bits_mipi`, `kmb_set_bit_mipi`, `kmb_clr_bit_mipi`, and `kmb_read_mipi` when using compound MIPI helper macros.

## Integration Points
`kmb_crtc.c` programs timing and vblank registers. `kmb_plane.c` programs layer config, DMA, CSC, and output format registers. `kmb_drv.c` handles LCD interrupts and syscon reset/clock bits. `kmb_dsi.c` programs MIPI TX and DPHY registers.

## Risks
Any bad offset or bit mask changes hardware behavior. Some macros compose offsets from layer/controller numbers, so callers must pass valid indices. Duplicated `DPHY_INIT_CTRL2` definition is harmless but indicates manual register-map maintenance.

## Test/Build Signals
Build validates macro availability. Runtime signals include correct 1080p timing, plane DMA, MIPI transfer, IRQ handling, and underflow recovery on Keem Bay hardware.

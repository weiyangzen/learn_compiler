# Research: sources/linux/drivers/video/fbdev/mmp/hw/mmp_ctrl.h

## Purpose

`mmp_ctrl.h` defines the Marvell MMP display controller register layout, bit fields, path helpers, DSI/LVDS constants, and private controller/path structures used by `mmp_ctrl.c` and `mmp_spi.c`.

## Important APIs/Data Structures

`struct lcd_regs` maps the common per-path video, graphics, cursor, timing, blanking, color-key, and vsync registers. `struct dsi_regs` and `struct dsi_lcd_regs` map DSI controller regions. `struct mmphw_path_plat` and `struct mmphw_ctrl` are the hardware driver's private state. Inline helpers include `overlay_is_vid()`, `path_to_ctrl()`, `ctrl_regs()`, and `path_regs()`.

## Control Flow

The header has no standalone runtime flow, but `path_regs()` selects the correct register window for PN, TV, or P2 paths and calls `BUG_ON(1)` for invalid IDs. Compile-time flow declares `lcd_spi_register()` only when `CONFIG_MMP_DISP_SPI` is enabled.

## Dependencies

It depends on `video/mmp_disp.h` for public MMP display types and on kernel MMIO types through its consumers. Its macros assume hardware register semantics for MMP/PXA display controllers.

## Integration Points

`mmp_ctrl.c` uses most timing, DMA, interrupt, and path macros. `mmp_spi.c` uses SPI and IRQ register macros. Panel and framebuffer drivers indirectly depend on these definitions through registered path/overlay operations.

## Risks

The header is large and includes several comments indicating guessed or duplicated definitions. Invalid path IDs trigger a kernel BUG. Register macros span multiple path types, DSI, LVDS, and SPI, so incorrect path selection can write unrelated hardware blocks.

## Test/Build Signals

Build signals are successful inclusion by controller and SPI code. Runtime signals include correct `path_regs()` selection for each platform path, expected DMA format bits, successful SPI command completion, and interrupt status clearing using the defined masks.

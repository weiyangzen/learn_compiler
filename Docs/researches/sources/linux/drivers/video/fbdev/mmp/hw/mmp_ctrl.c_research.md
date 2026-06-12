# Research: sources/linux/drivers/video/fbdev/mmp/hw/mmp_ctrl.c

## Purpose

`mmp_ctrl.c` is the hardware backend for Marvell MMP display controllers. It maps controller registers, initializes global/path defaults, registers display paths and overlay operations with the MMP core, handles interrupts, and programs path timing, overlay windows, pixel formats, addresses, and power state.

## Important APIs/Data Structures

`mmphw_overlay_ops` supplies `set_fetch`, `set_onoff`, `set_win`, and `set_addr` callbacks. `struct mmphw_ctrl` holds controller-global device, IRQ, clock, MMIO base, and path platform entries. `struct mmphw_path_plat` binds each registered `mmp_path` to controller-private path configuration.

## Control Flow

Probe retrieves memory, IRQ, and platform path configuration, allocates a flexible `mmphw_ctrl`, maps registers, requests IRQ, enables the controller clock, writes global defaults, then loops over platform paths and registers each with `mmp_register_path()`. Overlay methods write address, pitch, size, position, and DMA-format registers. Enabling an overlay toggles DMA fetch and powers the path/panel on or off depending on aggregate overlay status. Optional SPI registration occurs after path initialization.

## Dependencies

The file depends on platform data from `video/mmp_disp.h`, managed resource APIs, clock APIs, MMIO helpers, IRQ handling, `mmp_ctrl.h` register macros, and optionally `lcd_spi_register()` when `CONFIG_MMP_DISP_SPI` is enabled.

## Integration Points

It is the producer of `mmp_path` objects consumed by `mmpfb.c`, and it calls attached panel `set_onoff()` callbacks when path power changes. It also provides the register base used by `mmp_spi.c`.

## Risks

There is no remove callback to unregister paths or undo SPI registration. Pixel-clock division is integer-only and does not guard against a zero `pixclock_freq`. `ctrl_handle_irq()` clears interrupt bits in a loop but does not dispatch events. Path/panel lifetimes rely on global registry ordering.

## Test/Build Signals

Build signals require `CONFIG_MMP_DISP_CONTROLLER`. Runtime signals include successful MMIO mapping, IRQ request, clock enable, path registration logs, correct mode timing on display, overlay enable/disable behavior, and optional SPI host registration.

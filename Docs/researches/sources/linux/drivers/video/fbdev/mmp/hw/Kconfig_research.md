# Research: sources/linux/drivers/video/fbdev/mmp/hw/Kconfig

## Purpose

`mmp/hw/Kconfig` defines hardware-controller and LCD-SPI options for the Marvell MMP display subsystem.

## Important APIs/Data Structures

`MMP_DISP_CONTROLLER` enables the MMP display controller driver and depends on clocks, I/O memory, and supported SoCs or compile testing. `MMP_DISP_SPI` enables the controller's SPI port as an SPI master, depends on `MMP_DISP_CONTROLLER` and `SPI_MASTER`, and defaults to `y`.

## Control Flow

There is no runtime flow. Kconfig selects whether `mmp_ctrl.o` and `mmp_spi.o` are compiled.

## Dependencies

The hardware controller depends on `HAVE_CLK`, `HAS_IOMEM`, and PXA910/MMP2 or compile-test support. The SPI option additionally depends on Linux SPI master support.

## Integration Points

These symbols control the hardware backend used by `mmpfb.c` and panel drivers. Enabling SPI allows panels such as `tpo_tj032md01bw.c` to send initialization commands through the LCD controller SPI port.

## Risks

`MMP_DISP_SPI` defaults to enabled whenever dependencies are met, but runtime registration still assumes the controller can safely expose bus number 5. Platform data remains mandatory for successful controller probe.

## Test/Build Signals

Build signals include `mmp_ctrl.o` for controller support and `mmp_spi.o` for SPI support. Runtime signals include controller probe, path registration, clock acquisition, IRQ request, and SPI controller registration when enabled.

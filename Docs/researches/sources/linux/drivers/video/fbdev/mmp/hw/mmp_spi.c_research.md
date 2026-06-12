# Research: sources/linux/drivers/video/fbdev/mmp/hw/mmp_spi.c

## Purpose

`mmp_spi.c` exposes the LCD controller's SPI command port as a Linux SPI controller so panel drivers can send initialization and power commands.

## Important APIs/Data Structures

The public API is `lcd_spi_register(struct mmphw_ctrl *ctrl)`. The SPI controller uses `lcd_spi_setup()` for hardware setup and `lcd_spi_one_transfer()` for transfer execution. `lcd_spi_write()` writes one 8-, 16-, or 32-bit word and waits for the SPI interrupt bit.

## Control Flow

Registration allocates an SPI host, stores the display controller register base in controller private data, assigns bus number 5 and one chip select, installs setup/transfer callbacks, and registers the controller. Setup programs SPI width, clock count, chip select, enable bits, and I/O pad mode. Transfers iterate over each TX word and call `lcd_spi_write()`, which starts the command, polls interrupt status with timeout, clears start, and clears SPI IRQ status.

## Dependencies

The file depends on Linux SPI core, MMIO helpers, delay helpers, and SPI/I/O pad register definitions from `mmp_ctrl.h`.

## Integration Points

`mmp_ctrl.c` calls `lcd_spi_register()` after display paths are initialized when `CONFIG_MMP_DISP_SPI` is enabled. Panel drivers such as `tpo_tj032md01bw.c` bind to this SPI bus and use `spi_write()`.

## Risks

The SPI controller has no unregister path in this file. Bus number 5 is hard-coded to avoid conflicts but may still conflict on some systems. Only TX transfers are implemented; RX buffers and advanced SPI message features are ignored. Polling uses a fixed timeout and busy waits with `udelay(100)`.

## Test/Build Signals

Build signals require `CONFIG_MMP_DISP_SPI` and `SPI_MASTER`. Runtime signals include successful SPI host registration, panel `spi_setup()` success for 16-bit commands, no timeout during command writes, and visible panel initialization.

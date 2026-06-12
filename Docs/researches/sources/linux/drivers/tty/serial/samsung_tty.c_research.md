# Research: sources/linux/drivers/tty/serial/samsung_tty.c

## Purpose
Implements the Samsung SoC UART family driver for `ttySAC`, covering S3C64xx/S5PV210/Exynos/GS101/ARTPEC-style UARTs and Apple S5L UARTs. It supports platform and OF matching, per-SoC register layouts, console and early console, PIO and optional DMA transfer modes, clock-source selection, suspend/resume, and serial-core integration.

## Important APIs/Data Structures
`struct s3c24xx_uart_info` describes hardware type, FIFO masks/shifts, clock-select fields, register width, and feature flags. `struct s3c24xx_serial_drv_data` combines UART info, default platform config, and per-line FIFO sizes. `struct s3c24xx_uart_port` is the per-port state, embedding `struct uart_port` plus clocks, IRQs, DMA state, config, mode flags, and driver data. `struct s3c24xx_uart_dma` stores DMA channels, slave configs, buffers, cookies, descriptors, and transfer sizes. The `s3c64xx_serial_ops` and `apple_s5l_serial_ops` tables select startup/shutdown differences while sharing most data-path operations.

## Control Flow
Module init registers the console when configured and registers the platform driver. Probe chooses a port index from the `serial` OF alias or probe order, selects driver data from OF/platform IDs, initializes default port fields, applies DT FIFO and register-width properties, maps MMIO, gets IRQs and clocks, optionally allocates DMA state when `dmas` exists, masks/clears interrupts, resets FIFOs, registers the UART driver on first probe, adds the port, and then disables clocks until serial-core PM re-enables them. Startup requests the relevant IRQ handler, resets FIFOs, enables RX PIO mode, unmasks RX interrupts, and requests DMA channels when available. RX and TX paths choose PIO or DMA based on channel availability, transfer size, FIFO state, and timeout interrupts.

## Dependencies
Depends on Linux serial core, tty flip buffers, platform/OF matching, clock framework, DMA engine, DMA mapping, IRQ handling, Samsung serial register definitions from `linux/serial_s3c.h`, optional console polling, and optional PM sleep support. OF compatibles cover Samsung, Google, Axis, and Apple UART variants.

## Integration Points
Registers one `uart_driver` named `s3c2410_serial` with device name `ttySAC`. Platform IDs and OF match entries map SoC compatibles to `s3c24xx_serial_drv_data`. Console support uses `s3c24xx_serial_console`, `uart_console_write()`, and optional poll get/put. Early console declarations cover `samsung,s3c6400-uart`, `samsung,s5pv210-uart`, `samsung,exynos4210-uart`, `axis,artpec8-uart`, `samsung,exynos850-uart`, `google,gs101-uart`, and `apple,s5l-uart`. System sleep callbacks suspend/resume serial-core ports and restore interrupt masks in noirq resume.

## Risks
The driver has many SoC-specific register layouts sharing common code, so incorrect FIFO masks, `reg-io-width`, or clock-select data can silently corrupt operation. DMA mode depends on cache-line alignment and residue reporting; otherwise it falls back or can miscount bytes on stop/completion. `s3c24xx_serial_stop_rx()` calls `dmaengine_pause(dma->tx_chan)` while stopping RX, which is a fragile-looking dependency on DMA state. The driver unregisters the global UART driver from each remove path, which is risky if multiple ports are still present. Console flow-control mode temporarily disables RX during TX and can drop/skip RX if TX empty detection is wrong.

## Test/Build Signals
Build coverage depends on the selected architecture configs, OF, DMA, PM, and console options. Runtime validation should include DT/platform matching for each enabled compatible, `ttySAC` registration for all aliases, PIO RX/TX interrupts, DMA RX/TX completion and timeout fallback, baud clock selection across `clk_uart_baud*` sources, fractional divisor programming, CRTSCTS AFC, Apple S5L IRQ masks, console and early console output/read, suspend/resume/noirq interrupt-mask restoration, and multi-port probe/remove behavior.

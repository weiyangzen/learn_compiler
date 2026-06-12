# Research: sources/linux/drivers/spi/spi-omap-uwire.c

## Purpose

This file implements the legacy OMAP MicroWire controller as a SPI bitbang host. It maps the fixed OMAP1 uWire register block, programs chip-select-specific timing/mode registers, and provides half-duplex transmit or receive transfers of 1 to 16 bits per word.

## Important APIs/data structures

- `struct uwire_spi` embeds `struct spi_bitbang` and stores the functional clock.
- `struct uwire_state` stores the cached `div1_idx` divider for a SPI device.
- `uwire_base` and `uwire_idx_shift` are file-global register addressing state.
- `omap_uwire_configure_mode()` writes per-CS edge, polarity, ready-check, and divider flags into SR1/SR2.
- `wait_uwire_csr_flag()` polls CSR bits with a jiffies timeout and an optional early-exit mode for transitions that may be missed.
- `uwire_chipselect()` asserts/deasserts chip select and restores the cached divider.
- `uwire_txrx()` performs half-duplex register-driven read or write loops.
- `uwire_setup_transfer()` computes dividers and mode flags.

## Control flow

Probe allocates a SPI host, maps the fixed physical uWire region with `devm_ioremap()`, gets and enables the `"fck"` clock, writes initial SR3 state, fills controller capabilities, connects bitbang callbacks, and starts the bitbang engine. The driver is registered through `subsys_initcall()`, so it is initialized early for OMAP platform devices.

Setup allocates per-device `uwire_state` on first use and calls `uwire_setup_transfer()`. Transfer setup derives mode flags from `SPI_CPOL`, `SPI_CPHA`, and `SPI_CS_HIGH`, computes two-stage clock divisors from the functional clock and requested speed, caches the first divider in controller state, writes mode flags for the chip select, and returns an error if the requested speed is out of range.

The transfer path rejects empty transfers, then writes or reads one word at a time. TX waits for CSR idle, writes TDR, starts a write transaction, waits for the busy transition, and accounts for one or two bytes. RX starts a read transaction, waits for data-ready and not-busy state, reads RDR, masks to the requested word length, and stores one or two bytes. The controller is marked half-duplex, so the code chooses TX or RX path rather than full-duplex exchange.

## Dependencies

The driver depends on OMAP1 SoC headers, a fixed physical register address, the SPI bitbang core, platform devices, clocks, raw 16-bit MMIO accessors, and legacy module init/exit. It does not use OF matching in this file.

## Integration points

The SPI core integration is through `spi_bitbang_start()` with chipselect, setup-transfer, and txrx callbacks. The controller advertises `SPI_CPOL`, `SPI_CPHA`, `SPI_CS_HIGH`, bits-per-word range 1 to 16, four chip selects, bus number 2, and `SPI_CONTROLLER_HALF_DUPLEX`. Platform alias `"omap_uwire"` binds the driver.

## Risks

The driver uses global `uwire_base`, a fixed physical address, and raw accessors, so it is tightly coupled to legacy OMAP1 hardware. `BUG_ON(wait_uwire_csr_flag(...))` in chip select can panic the kernel on a hardware timeout. The TX path contains timeout polling and a comment noting possible missed busy transitions at higher MPU clocks. DMA is not implemented, and transfer overlap is explicitly left as a revisit.

## Test/build signals

Build signals include `subsys_initcall(omap_uwire_init)`, `module_exit(omap_uwire_exit)`, module alias, and module metadata. Runtime signals include clock acquisition failure, ioremap failure, bitbang start failure, setup return codes for invalid speed/dividers, and timeout diagnostics from `wait_uwire_csr_flag()`.

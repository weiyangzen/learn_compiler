# Research: sources/linux/drivers/spi/spi-orion.c

## Purpose

This file implements the Marvell Orion/Armada SPI controller driver. It provides a register-polled SPI host supporting 8- and 16-bit words, Armada-specific baud-rate calculation, optional direct write access windows for TX-only transfers, runtime PM, and SoC-specific timing errata handling.

## Important APIs/data structures

- `struct orion_spi_dev` describes SoC type, max/min divisors, max frequency, prescale mask, and the Armada 380 50 MHz AC timing erratum.
- `struct orion_spi` stores the SPI controller, register base, core and optional AXI clocks, device data, and per-chip-select direct-access mapping.
- `struct orion_child_options` and `struct orion_direct_acc` store optional direct write windows parsed from child resources.
- `orion_spi_baudrate_set()` computes and writes the clock prescaler.
- `orion_spi_setup_transfer()` applies mode, erratum timing, speed, and word length.
- `orion_spi_write_read_8bit()` and `orion_spi_write_read_16bit()` perform one word at a time.
- `orion_spi_write_read()` chooses direct access or PIO.

## Control flow

Probe allocates a SPI host, sets bus number from platform id or OF `cell-index`, installs SPI callbacks, gets SoC data from OF match data, enables the core clock and optional AXI clock, computes min/max SPI speeds, maps controller registers, scans available child nodes for direct-access address resources, enables runtime PM, resets the controller, and registers it.

Setup resumes the device under PM when configured, programs mode/speed/word length, then suspends again. Transfers call setup for the specific transfer and then write/read if `len` is nonzero. In normal PIO mode each word clears the interrupt cause register, writes the TX register, polls the interrupt cause register until ready or timeout, and reads the RX register if requested. For 8-bit transfers with `SPI_CS_WORD`, native chip select is toggled for each byte with a small delay. For 16-bit transfers, unaligned little-endian helpers are used. If a direct-access mapping exists, the transfer is TX-only, 8-bit, and not `SPI_CS_WORD`, the driver writes the TX buffer directly through the mapped window using repeated I/O writes.

Remove unregisters the controller, synchronizes runtime PM, disables the optional AXI clock, and releases the controller.

## Dependencies

The driver depends on platform resources, OF match data and child-node address translation, clocks, runtime PM, MMIO, unaligned helpers, SPI core callbacks, and optional GPIO descriptors for chip select. It does not use DMA.

## Integration points

The controller registers `set_cs`, `transfer_one`, and `setup` callbacks and advertises `SPI_CPHA`, `SPI_CPOL`, `SPI_LSB_FIRST`, `SPI_CS_WORD`, 8/16-bit word support, GPIO chip-select support, and automatic runtime PM. OF compatibles cover Orion and several Armada variants. Child node `reg` values and translated address resources enable per-CS direct access.

## Risks

PIO readiness polling has a fixed microsecond loop and returns partial transfer counts on timeout. Direct mode is write-only and only maps one page, so it is deliberately narrow. Clock divisor calculations differ between Orion and Armada hardware; invalid low speeds can fail setup. The native chip-select polarity is inverted relative to SPI core expectations, making `SPI_CS_HIGH`, GPIO CS, and direct native CS handling sensitive. The Armada 380 timing workaround only triggers for a precise clock/speed/mode combination.

## Test/build signals

Build signals include `module_platform_driver(orion_spi_driver)`, OF table metadata, platform alias, and module metadata. Runtime signals include clock mapping/enabling errors, direct-access configuration logs, timeout error messages for TX readiness, controller registration errors, and runtime PM clock enable/disable paths.

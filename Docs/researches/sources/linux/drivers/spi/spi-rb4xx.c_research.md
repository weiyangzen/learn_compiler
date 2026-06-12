# Research: sources/linux/drivers/spi/spi-rb4xx.c

## Purpose

This file implements a minimal SPI controller for MikroTik RB4xx boards using AR71xx-style SPI/GPIO registers. It bitbangs outgoing bytes through controller registers and supports a special dual-output mode where CS2 carries a second bit per clock for CPLD transfers.

## Important APIs/data structures

- `struct rb4xx_spi` stores the mapped register base and AHB clock.
- Register helpers `rb4xx_read()` and `rb4xx_write()` wrap raw MMIO access.
- Bitbang helpers `do_spi_clk()`, `do_spi_byte()`, `do_spi_clk_two()`, and `do_spi_byte_two()` generate one-bit or two-bit clocked output.
- SPI controller hooks are `rb4xx_transfer_one()` and `rb4xx_set_cs()`.
- `rb4xx_spi_probe()` maps resources, enables the AHB clock, configures controller capabilities, registers the controller, and enables SPI GPIO mode.

## Control flow

Probe maps the platform MMIO resource, allocates a SPI host, enables the `"ahb"` clock, sets bus number zero, three chip selects, 8-bit word support, `SPI_TX_DUAL` capability, mandatory TX buffer flag, and installs transfer/chip-select hooks. It registers the controller with devm management and writes `AR71XX_SPI_FS_GPIO` to enable SPI operation.

For each transfer, `rb4xx_transfer_one()` determines the base IOC chip-select pattern. Chip select 2 is treated as MMC and uses CS0 asserted; other devices share boot flash/CPLD behavior and use CS1 asserted. Each TX byte is clocked MSB-first either one bit at a time or two bits at a time when `tx_nbits == SPI_NBITS_DUAL`. If an RX buffer is present, the read data shift register is sampled after each byte. The transfer is finalized synchronously.

`rb4xx_set_cs()` only deselects by writing both CS0 and CS1 high when requested, because active select state is interleaved with data clocking in `rb4xx_transfer_one()`.

## Dependencies

The driver depends on platform device resources, clocks, OF matching, raw MMIO, and the SPI core. It does not use interrupts or DMA.

## Integration points

- Registered as platform driver `"rb4xx-spi"`.
- Matched by OF compatible `"mikrotik,rb4xx-spi"`.
- Exposes three chip selects and 8-bit transfers.
- Uses `SPI_CONTROLLER_MUST_TX`, so transfers must provide TX data.
- Dual TX mode is exposed through `SPI_TX_DUAL`.

## Risks

- The boot flash and CPLD share CS0 at the board level; correctness relies on command-set non-overlap and the custom CS handling in this driver.
- RX support is minimal and samples one register after each transmitted byte.
- There is no timing delay abstraction; bus timing is determined by CPU/MMIO write speed.
- Only TX dual mode is supported, and dual-bit output repurposes CS2.

## Test/build signals

Build requires platform, clock, OF, and SPI support. Runtime signals include successful AHB clock enablement, controller registration, SPI GPIO mode write, and working synchronous transfers without SPI core complaints about missing mandatory TX buffers.

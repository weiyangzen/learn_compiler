# Research: sources/linux/drivers/spi/spi-sh-sci.c

## Purpose

This file implements a bit-banged SPI controller using SH SCI pins. It drives SCK and TXD through the SCI serial control/status pin register and samples RXD from the same register, exposing the result through the SPI bitbang framework.

## Important APIs and Data Structures

- `struct sh_sci_spi` embeds `struct spi_bitbang`, stores the mapped SCI register base, cached output value, platform `sh_spi_info`, and platform device.
- `setbits()`, `setsck()`, `setmosi()`, and `getmiso()` provide GPIO-like pin operations for the bitbang helpers.
- Mode-specific callbacks `sh_sci_spi_txrx_mode0()` through `mode3()` delegate to `bitbang_txrx_be_cpha0()` or `bitbang_txrx_be_cpha1()`.

## Control Flow

Probe allocates a SPI host, requires platform data, fills the bitbang controller bus number and chip-select count, installs chip-select and per-mode transfer callbacks, maps the SCI memory resource, initializes output pins, and starts the bitbang engine.

Transfer timing and bit shifting are handled by the included `spi-bitbang-txrx.h` helpers. Chip-select changes call an optional platform-provided `chip_select()` function. Remove stops the bitbang engine, clears initialized pins, unmaps registers, and releases the controller.

## Dependencies

The driver depends on the SPI core, SPI bitbang framework, SH platform SPI data from `<asm/spi.h>`, MMIO accessors, platform devices, and nanosecond delay support through the bitbang helpers.

## Integration Points

The platform driver name is `"spi_sh_sci"` and the module alias is `"platform:spi_sh_sci"`. Platform data supplies `bus_num`, `num_chipselect`, and optional chip-select callback. The SPI core sees a software-driven controller rather than a hardware FIFO/DMA controller.

## Risks

The driver has no OF match table and depends on legacy platform data. `setbits()` intentionally avoids read-modify-write because input reads expose pin state; correctness depends on the cached `sp->val`. SCI pin sharing is unsafe unless this driver is the only SCSPTR user, as noted in the code. Performance is limited by bitbang timing and CPU execution.

## Test and Build Signals

The file registers with `module_platform_driver(sh_sci_spi_drv)`. Probe failure points include host allocation, missing platform data, missing memory resource, failed `ioremap()`, and `spi_bitbang_start()` failure. The remove path explicitly undoes pin initialization and bitbang registration.

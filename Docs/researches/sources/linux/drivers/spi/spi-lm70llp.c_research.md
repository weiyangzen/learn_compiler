# Research: sources/linux/drivers/spi/spi-lm70llp.c

## Purpose
`spi-lm70llp.c` is a development-oriented parport-to-SPI adapter for the National Semiconductor LM70 LLP evaluation board. It bit-bangs SPI over parallel-port pins and instantiates an `lm70` SPI device for the hwmon LM70 driver.

## Important APIs/data structures
- `struct spi_lm70llp` embeds `struct spi_bitbang`, tracks the parport and pardevice, stores board info, and keeps the created LM70 `spi_device`.
- `lm70_chipselect()` drives board-specific CS wiring.
- `lm70_txrx()` uses `bitbang_txrx_be_cpha0()` from `spi-bitbang-txrx.h`.
- `spi_lm70llp_attach()` and `spi_lm70llp_detach()` are parport driver hooks.

## Control flow
The parport core calls `spi_lm70llp_attach()` for a matching port. The driver enforces a single global instance, allocates an SPI host, wires `spi_bitbang` callbacks for 3-wire mode, exclusively registers and claims the parport, starts bitbang operation, powers the LM70 board, fills `spi_board_info` with modalias `lm70`, and creates the SPI device. Detach stops bitbang, powers down the port, releases/unregisters the parport device, drops the SPI controller reference, and clears the singleton.

## Dependencies
The driver depends on parport device callbacks, the SPI bitbang helper, `spi-bitbang-txrx.h`, and the LM70 protocol driver for the created `lm70` modalias. Source-visible module wiring uses `module_parport_driver(spi_lm70llp_drv)` and module metadata.

## Integration points
It registers as a `parport_driver` named `spi-lm70llp`. The SPI integration is through `spi_bitbang_start()` and `spi_new_device()` rather than OF or ACPI enumeration. The created device uses 3-wire SPI mode 0, chip select 0, and max speed 6 MHz.

## Risks
The global singleton is explicitly described as an exclusive-open shortcut, so multiple boards/ports are unsupported. The attach path assumes the LM70 is physically present and does not probe it. MOSI is not fully implemented, limiting shutdown/manufacturer-ID workflows. Parport timing and inverted SIO wiring are board-specific and fragile.

## Test/build signals
Source-level build signals include the parport-driver declaration, bitbang callback assignments, and inclusion of `spi-bitbang-txrx.h`. Runtime signals include attach failure logs, `spi_bitbang_start` warnings, `spi_new_device failed`, and successful binding of the separate `lm70` driver. Functional validation requires the LM70 LLP board on a parallel port.

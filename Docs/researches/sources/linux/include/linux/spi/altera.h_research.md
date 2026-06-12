# Research: sources/linux/include/linux/spi/altera.h

## Purpose
This header exposes platform data, runtime state, and shared helper prototypes for the Altera SPI controller driver.

## Important APIs/data structures
`ALTERA_SPI_MAX_CS` caps chip selects at 32. `struct altera_spi_platform_data` provides mode bits, chip-select count, supported bits-per-word mask, and board devices. `struct altera_spi` stores IRQ, transfer length/count, bytes per word, interrupt mask, TX/RX buffers, regmap, register offset, and device pointer. Helpers are `altera_spi_irq()` and `altera_spi_init_host()`.

## Control flow
Platform code supplies controller capabilities and devices. The controller driver initializes a `spi_controller` through `altera_spi_init_host()`, uses `altera_spi` as per-controller state, and services interrupts through `altera_spi_irq()`.

## Dependencies
It depends on interrupt handling, regmap, SPI core declarations, and kernel integer types.

## Integration points
The header links Altera controller implementations with the SPI core and optional statically described SPI board devices.

## Risks
Chip-select count must not exceed the hardware maximum. Transfer state fields are mutable during interrupt-driven IO, so driver locking and IRQ sequencing matter.

## Test/build signals
Build signals include the controller driver resolving helper declarations. Runtime signals include successful host registration, interrupt-driven transfer completion, and correct regmap offset use.

# Research: sources/linux/drivers/gpio/gpio-max7301.c

## Purpose
This SPI wrapper driver supports the Maxim MAX7301 GPIO expander by providing 16-bit SPI command transfers to the shared MAX730x core.

## Important APIs/Data Structures
The driver allocates `struct max7301`, fills its `read`, `write`, and `dev` fields, and uses the shared core functions `__max730x_probe` and `__max730x_remove`. `max7301_spi_write` forms a 16-bit write word, while `max7301_spi_read` performs a read command followed by receiving a 16-bit result.

## Control Flow
Probe forces `spi->bits_per_word = 16`, calls `spi_setup`, allocates shared state, installs SPI callbacks, and calls the shared probe. Remove delegates to shared remove. Init registers the SPI driver at `subsys_initcall` after SPI postcore initialization and before many GPIO consumers.

## Dependencies
It depends on SPI core APIs, `linux/spi/max7301.h`, and the shared MAX730x implementation.

## Integration Points
The SPI device ID is `max7301`. It integrates with the shared core by implementing the bus transaction contract expected by `struct max7301`.

## Risks
The driver assumes 16-bit transfers are supported by the SPI controller. Read operations depend on MAX7301's two-phase read semantics handled by `spi_write_then_read`. Any shared-core failure after power-up is returned directly from probe.

## Test/Build Signals
Build signals include SPI driver registration and shared-core linkage. Runtime validation should cover 16-bit setup failures, write/read command encoding, successful delegation to `__max730x_probe`, early init ordering, and remove-time power-down through shared code.

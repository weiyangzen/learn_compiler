# Research: sources/linux/include/linux/spi/mmc_spi.h

## Purpose
This header defines platform data and helpers for using an SPI device as an MMC/SD card slot controller.

## Important APIs/data structures
`struct mmc_spi_platform_data` provides optional init/exit callbacks for card-detect IRQ hookup, MMC capability masks, detect debounce delay, power-up delay, OCR voltage mask, and `setpower()` callback. Public helpers are `mmc_spi_get_pdata()` and `mmc_spi_put_pdata()`.

## Control flow
The MMC-over-SPI driver obtains platform data for a `spi_device`, initializes optional card-detect handling, passes capability fields to the MMC core, and uses `setpower()` to manage slot power. Teardown releases platform data and calls board exit logic.

## Dependencies
It depends on the SPI core, interrupt types, and forward declarations for `struct device` and `struct mmc_host`.

## Integration points
The header bridges SPI transport, MMC core capabilities, card-detect IRQ wiring, and board-specific power control.

## Risks
The comments note the abstraction is not inherently SPI-specific. Incorrect OCR masks or power delays can prevent card initialization. Callback context and IRQ hookup must be matched carefully.

## Test/build signals
Build signals include MMC SPI driver compilation. Runtime signals include card detection, voltage negotiation, power sequencing, and capability propagation to MMC core.

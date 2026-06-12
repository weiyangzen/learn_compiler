# Research: sources/linux/include/linux/spi/libertas_spi.h

## Purpose
This header defines board-specific platform data for the Libertas SPI WLAN driver.

## Important APIs/data structures
`struct libertas_spi_platform_data` contains `use_dummy_writes` to select one of two SPI read methods and optional board-specific `setup()` and `teardown()` callbacks that receive the `spi_device`.

## Control flow
The WLAN driver reads `use_dummy_writes` during setup to choose its read strategy, then invokes platform setup/teardown around device initialization and removal.

## Dependencies
It forward-declares `struct spi_device` and relies on kernel integer types.

## Integration points
The platform data links the Libertas SPI network driver to board-specific GPIO, power, reset, or clock setup.

## Risks
The wrong read method can break communication, especially at slow SPI clock rates. Setup/teardown callbacks must be balanced and handle partial-probe failure paths.

## Test/build signals
Build signals are WLAN board glue and driver compilation. Runtime signals include firmware/device communication succeeding with the selected dummy-write mode.

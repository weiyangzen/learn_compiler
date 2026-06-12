# Research: sources/linux/drivers/iio/frequency/Kconfig

## Purpose
This Kconfig file defines IIO frequency synthesizer, DDS/PLL, and clock distribution driver options for the listed Analog Devices frequency-related drivers.

## Important APIs and Data Structures
The listed symbols are `AD9523`, `ADF4350`, `ADF4371`, `ADF4377`, `ADMFM2000`, `ADMV1013`, `ADMV1014`, `ADMV4420`, and `ADRF6780`. Dependencies include SPI, `REGMAP_SPI`, `COMMON_CLK`, `GPIOLIB`, and `64BIT` depending on driver needs.

## Control Flow
The menu groups AD9523 under clock generator/distribution and the remaining listed synthesizers/converters under PLL frequency synthesizers. Selecting each tristate controls whether its matching object is built.

## Dependencies
Dependencies encode implementation requirements: SPI for register buses, common clock for drivers that consume or provide clocks, GPIOLIB for GPIO-only ADMFM2000, and 64-bit arithmetic for ADMV1014.

## Integration Points
The frequency Makefile consumes these symbols to build the corresponding `.o` files. Device-tree compatible strings in the C files bind runtime devices after configuration enables the driver.

## Risks
Some entries select `REGMAP_SPI` while older/manual SPI drivers do not; changing driver internals should keep these selections aligned. The menu includes `ADRF6780`, which is outside this work item but still appears in this Kconfig file.

## Test/Build Signals
Configuration tests should enable each listed symbol as built-in and module where allowed. Dependencies should hide unavailable options when SPI, common clock, GPIOLIB, or 64-bit support is missing.

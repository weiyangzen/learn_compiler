# Research: sources/linux/drivers/iio/dac/rohm-bd79703.c

## Purpose
This file implements an SPI IIO driver for ROHM BD79700, BD79701, BD79702, and BD79703 8-bit voltage DACs. It handles variants with 2, 3, 4, or 6 channels and variant-specific full-scale reference wiring.

## Important APIs/Data Structures
`struct bd79703_data` stores the regmap and full-scale voltage in microvolts. `struct bd7970x_chip_data` describes variant name, channel table, channel count, and whether the chip has a separate `vfs` supply. Channel specs use `address` to encode the SPI command mode/channel address; BD79702 uses non-linear channel-to-address mapping.

## Control Flow
Probe gets match data, allocates the IIO device, initializes SPI regmap, enables either `vcc` alone or `vcc` plus `vfs` depending on the variant, stores full-scale voltage, assigns channels and direct-mode info, writes zero to the all-output register, and registers the device. Scale reads return `vfs / 1000` over `2^8`. Raw writes validate 0-255 and write the value to the channel's address.

## Dependencies
The driver depends on SPI, regmap SPI, regulators, OF/SPI match data, and IIO direct mode.

## Integration Points
OF compatibles and SPI IDs identify the BD7970x variant. IIO exposes voltage output raw and shared scale. For BD79702/BD79703, both `vcc` and `vfs` supplies matter; for BD79700/BD79701, `vcc` is the full-scale source.

## Risks
The write callback does not check `mask`, so any write_raw mask with an in-range value would write the DAC register. Raw readback is not implemented despite raw being exposed as writable. The 12-bit SPI command is modeled through 16-bit regmap transfers with discarded high address bits; regmap configuration must stay aligned with that convention. Initialization writes all outputs to zero.

## Test/Build Signals
The driver registers through `module_spi_driver(bd79703_driver)`. Probe errors cover missing match data, regmap init, regulator enable/read, zero-output write, and IIO registration. Runtime tests should cover variant channel counts, BD79702 address mapping, scale from `vcc`/`vfs`, raw range rejection, and the write mask behavior.

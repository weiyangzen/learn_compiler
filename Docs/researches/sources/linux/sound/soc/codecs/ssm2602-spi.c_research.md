# Research: sources/linux/sound/soc/codecs/ssm2602-spi.c

## Purpose
This file is the SPI transport driver for SSM2602 codecs. It creates an SPI regmap and delegates all codec behavior to the shared SSM2602 core.

## Important APIs/data structures
`ssm2602_spi_probe()` calls `devm_regmap_init_spi()` with `ssm2602_regmap_config` and invokes `ssm2602_probe()` with type `SSM2602`. The SPI driver and OF match table bind the device.

## Control flow
Probe is a straight pass-through: initialize regmap, call shared probe, and rely on `module_spi_driver()` for registration lifecycle. No SPI-specific runtime callbacks are present.

## Dependencies
It depends on Linux SPI, regmap, ASoC headers, and `ssm2602.h`.

## Integration points
OF compatible is `adi,ssm2602`, and the SPI driver name is `ssm2602`. It supports only the SSM2602 variant path, unlike the I2C glue which lists SSM2603/SSM2604 as well.

## Risks
Variant support is narrower than I2C. Any board using SSM2604 over SPI would need extension. All hardware behavior, including reset and power sequencing, is in the core and assumes the SPI regmap is compatible with the 7-bit register/9-bit value layout.

## Test/build signals
Build signal is module compilation and exported-symbol linkage. Runtime signal is SPI probe reaching `ssm2602_probe()` and successful ASoC component registration.

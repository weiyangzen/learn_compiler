# Research: sources/linux/sound/soc/codecs/pcm186x-spi.c

## Purpose
This file is the SPI transport wrapper for the TI PCM186x ADC family. It binds SPI devices and Device Tree compatibles for PCM1862, PCM1863, PCM1864, and PCM1865, creates an SPI-backed regmap, and hands all codec behavior to the shared PCM186x core.

## Important APIs/data structures
- `pcm186x_spi_probe()` is the only runtime entry point; it obtains the chip type from `spi_get_device_id(spi)->driver_data`, uses `spi->irq`, and calls `devm_regmap_init_spi()`.
- `pcm186x_of_match[]` maps `ti,pcm1862` through `ti,pcm1865` to `enum pcm186x_type` values.
- `pcm186x_spi_id[]` provides the SPI modalias table with the same type data.
- `pcm186x_spi_driver` registers the probe function, ID table, and OF match table via `module_spi_driver()`.

## Control flow
At probe, the SPI core supplies a `struct spi_device`. The driver creates a regmap using the shared `pcm186x_regmap` configuration, returns any regmap error immediately, then calls `pcm186x_probe(&spi->dev, type, irq, regmap)`. There is no custom remove path because all allocations are device-managed or handled by the shared core.

## Dependencies
The file depends on Linux SPI, module, and regmap infrastructure plus `pcm186x.h` for `pcm186x_regmap`, `pcm186x_probe()`, and device type constants. The real ASoC component registration, regulators, controls, DAPM graph, clocking, and power behavior are all dependencies on `pcm186x.c`.

## Integration points
Integration occurs through SPI modalias matching and OF compatible matching. The wrapper exports module tables for autoloading and exposes the codec to the ASoC layer only indirectly through the shared probe call.

## Risks
The probe assumes `spi_get_device_id(spi)` is present; OF-only instantiation still needs a matching SPI ID path to provide `driver_data`. IRQ is passed through but the shared PCM186x core in this file set does not visibly consume it. Any mismatch between OF data and SPI ID data would select the wrong channel/control variant.

## Test/build signals
Build coverage requires `CONFIG_SPI`, regmap SPI support, and the shared PCM186x codec object. Useful runtime signals are successful module autoload from `ti,pcm186x` compatibles, regmap initialization success, and successful `pcm186x_probe()` registration.

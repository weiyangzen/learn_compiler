# Research: sources/linux/sound/soc/codecs/pcm3168a-spi.c

## Purpose
This file is the SPI wrapper for the PCM3168A codec. It creates a SPI-backed regmap and delegates probe, remove, and runtime PM behavior to the shared PCM3168A codec core.

## Important APIs/data structures
- `pcm3168a_spi_probe()` calls `devm_regmap_init_spi()` with `pcm3168a_regmap` and then `pcm3168a_probe()`.
- `pcm3168a_spi_remove()` calls `pcm3168a_remove()`.
- `pcm3168a_spi_id[]` and `pcm3168a_of_match[]` match `pcm3168a` and `ti,pcm3168a`.
- `pcm3168a_spi_driver` wires in `pm_ptr(&pcm3168a_pm_ops)`.

## Control flow
The SPI core matches the device, probe initializes regmap, and the shared core performs reset, regulators, clock setup, runtime PM, and ASoC registration. Remove delegates cleanup to the shared core.

## Dependencies
The file depends on SPI, module, ASoC, regmap SPI support, and declarations from `pcm3168a.h`.

## Integration points
Firmware integration uses the SPI modalias and OF compatible. Runtime integration with ASoC and PM is through `pcm3168a_probe()`, `pcm3168a_remove()`, and `pcm3168a_pm_ops`.

## Risks
The wrapper itself has little logic; risks are mainly failed SPI regmap initialization or missing core symbols. The SPI bus must support the register protocol expected by the shared `regmap_config`.

## Test/build signals
Useful signals are successful SPI probe, core component registration, and runtime suspend/resume paths being invoked through the driver PM ops.

# Research: sources/linux/sound/soc/codecs/pcm3168a-i2c.c

## Purpose
This file is the I2C wrapper for the PCM3168A multi-channel codec. It creates an I2C regmap and delegates all codec behavior to the shared PCM3168A core.

## Important APIs/data structures
- `pcm3168a_i2c_probe()` initializes the I2C regmap with `pcm3168a_regmap` and calls `pcm3168a_probe()`.
- `pcm3168a_i2c_remove()` calls `pcm3168a_remove()`.
- `pcm3168a_i2c_id[]`, `pcm3168a_acpi_match[]`, and `pcm3168a_of_match[]` provide I2C, ACPI, and OF matching.
- `pcm3168a_i2c_driver` includes runtime PM ops via `pm_ptr(&pcm3168a_pm_ops)`.

## Control flow
Probe creates the regmap and hands control to the core probe. Remove delegates to the core remove path. Power-management callbacks are supplied by the core through the driver's `pm` pointer.

## Dependencies
The wrapper depends on Linux I2C, module/device ID infrastructure, ASoC headers, and `pcm3168a.h`. It requires the shared core for regmap config, probe/remove, and PM ops.

## Integration points
It integrates with firmware through `ti,pcm3168a`, ACPI IDs `PCM3168A` and `104C3168`, and the I2C ID table. It exposes the same ASoC component as the SPI wrapper because the core is transport-neutral.

## Risks
All state allocation is in the shared core, so this wrapper is small; main risks are match-table mismatches and PM op availability. Remove must be called so the core can assert reset and disable runtime PM.

## Test/build signals
Signals include successful I2C regmap initialization, shared probe success, PM ops link success, and core remove execution on device removal.

# Research: sources/linux/sound/soc/codecs/cs42xx8-i2c.c

## Purpose

This file provides the I2C bus glue for the shared Cirrus Logic CS42448/CS42888 codec core implemented in `cs42xx8.c`.

## Important APIs and Data Structures

- `cs42xx8_i2c_probe()` retrieves match-specific `struct cs42xx8_driver_data`, initializes an I2C regmap using `cs42xx8_regmap_config`, calls `cs42xx8_probe()`, enables runtime PM, and requests idle.
- `cs42xx8_i2c_remove()` disables runtime PM.
- OF match data maps `"cirrus,cs42448"` to `cs42448_data` and `"cirrus,cs42888"` to `cs42888_data`.
- I2C IDs provide the same driver data for non-OF matching.
- The I2C driver's PM pointer uses the shared `cs42xx8_pm` operations.

## Control Flow

Probe is a short delegation path: identify chip variant from match data, create regmap, call the common probe, then enable runtime power management. Remove only disables runtime PM because device-managed resources and the common runtime suspend path handle the rest.

## Dependencies

The file depends on I2C, module device tables, runtime PM, ASoC includes, and the exported declarations in `cs42xx8.h`.

## Integration Points

It binds platform descriptions to the shared core through OF compatibles and I2C IDs. The common core supplies the actual component, DAI, controls, regmap configuration, and PM behavior.

## Risks

Missing match data causes probe failure before regmap creation, so any new compatible or ID must include a valid `cs42xx8_driver_data` pointer. Runtime PM is enabled only after common probe succeeds; failures before that rely on common-probe cleanup paths. The driver assumes I2C is the transport for this binding and does not add extra bus-specific reset or clock handling.

## Test and Build Signals

Build signals include successful linkage against `cs42xx8_probe`, `cs42xx8_regmap_config`, `cs42xx8_pm`, and variant data symbols. Runtime signals include match-data discovery, successful common probe, runtime PM enablement, and clean PM disable on remove.

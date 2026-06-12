# Research: sources/linux/drivers/regulator/max77620-regulator.c

## Purpose
This platform driver exposes the regulator blocks of MAX77620, MAX20024, and MAX77663 PMIC variants. It handles SD buck and LDO rails, FPS sequencing, power modes, ramp/slew settings, power-OK configuration, and suspend/resume state restoration.

## Important APIs/data structures
`enum max77620_regulators` indexes the PMIC rails. `struct max77620_regulator_info` describes each rail's descriptor, type, FPS register, config register, enable mask, power mode mask, and sleep bits. `struct max77620_regulator_pdata` stores DT-provided active/suspend FPS source and slots, power-OK control, and ramp setting. `struct max77620_regulator` owns the parent regmap, chip ID, per-rail info array, pdata array, and suspend state.

## Control flow
`max77620_regulator_probe()` gets the parent `max77620_chip`, selects the variant-specific rail table, initializes each regulator with `max77620_init_pmic()`, and registers all descriptors. The OF parse callback reads `maxim,active-fps-*`, `maxim,suspend-fps-*`, `maxim,power-ok-control`, and `maxim,ramp-rate-setting`. Runtime ops translate enable/disable and regulator modes into chip power-mode values. Suspend saves state and applies suspend FPS/power settings; resume restores active settings.

## Dependencies
The driver depends on the MAX77620 MFD parent for regmap, chip ID, and IRQ/power definitions. It also uses OF regulator callbacks, platform devices, and regulator core helpers for voltage tables and regmap-backed operations.

## Integration points
Platform IDs include MAX77620, MAX20024, and MAX77663 regulator children. DT regulator nodes can tune FPS sequencing and slew behavior per rail, integrating regulator state with the PMIC's flexible power sequencer.

## Risks
Incorrect FPS source/slot DT values can change boot or suspend power order. Several helper paths directly update shared PMIC config registers, so variant table accuracy is critical. Suspend/resume behavior depends on preserving per-rail mode state and should be tested on boards that use low-power states.

## Test/build signals
Build with the MAX77620 MFD parent and regulator support. Runtime signals include successful registration of the variant's rail count, accepted DT FPS properties, correct mode transitions, and suspend/resume traces showing saved and restored rail configuration.

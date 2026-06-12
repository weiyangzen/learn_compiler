# Research: sources/linux/drivers/power/supply/max1720x_battery.c

## Purpose

This I2C driver exposes Maxim MAX17201/MAX17205 ModelGauge M5 fuel gauges as battery power supplies. It reports health, presence, capacity, voltage, charge, temperature, current, time estimates, model name, and manufacturer. It also exposes a read-only NVMEM view of configuration tables and sysfs attributes for auxiliary/internal temperatures stored in the nonvolatile register address space.

## Important APIs and Data Structures

`struct max1720x_device_info` stores the volatile regmap, ancillary NVMEM regmap, ancillary I2C client, and sense resistor value. `max1720x_regmap_cfg` describes the volatile 8-bit register map with readable and volatile ranges, while `max1720x_nvmem_regmap_cfg` describes the ancillary NVMEM address. `max1720x_nvmem_cells` maps named two-byte NVMEM cells over the table region.

Main power-supply callbacks are in `max1720x_battery_get_property()`. Conversion helpers implement register-to-power-supply units for time, percent, voltage, capacity, temperature, and current. `max172xx_battery_health()` maps latched status bits to `POWER_SUPPLY_HEALTH_*` values and clears non-self-clearing event bits.

## Control Flow

Probe allocates state, initializes the main I2C regmap, then calls `max1720x_probe_nvmem()`. The NVMEM probe creates an ancillary I2C device at address `0xb`, registers a cleanup action to unregister it, creates a second regmap, reads `MAX1720X_NRSENSE`, applies a 10 mOhm fallback when uncalibrated, and registers the NVMEM provider. After that, probe registers the `max1720x` battery power supply with the temperature sysfs attribute group.

Property reads are direct register reads followed by conversion. Presence is special-cased to return present false rather than surfacing an I2C error, preserving sysfs readability when the battery is inaccessible.

## Dependencies

The driver depends on I2C, regmap, the power_supply class, NVMEM provider support, `i2c_new_ancillary_device()`, and unaligned/bulk register access. Device matching is via OF compatible `maxim,max17201`; model-name reporting differentiates MAX17201 and MAX17205 through the device-name register bits.

## Integration Points

The registered NVMEM device exposes battery-gauge configuration/calibration cells to other kernel consumers. The power_supply device exposes standard battery properties to user space and kernel consumers. The sysfs group adds `temp_ain1`, `temp_ain2`, and `temp_int` on the power_supply device.

## Risks

Capacity and current are only as accurate as the NVMEM `RSense` calibration; an uncalibrated value silently falls back to 10 mOhm with a warning. The health function clears some alert bits during reads, so health polling has side effects. The NVMEM register layout is tightly encoded through a long static cell table, making off-by-two offset mistakes costly. Ancillary I2C setup must be supported by the adapter and board design.

## Test and Build Signals

Build requires I2C, regmap, NVMEM, and power_supply support. Runtime validation should check the `max1720x` power supply appears, NVMEM registration succeeds, `RSense` is read or warning-fallback is emitted, model-name detection returns MAX17201/MAX17205, and sysfs temperature attributes read sensible Celsius values. Unit checks can verify the conversion helpers against datasheet register examples.

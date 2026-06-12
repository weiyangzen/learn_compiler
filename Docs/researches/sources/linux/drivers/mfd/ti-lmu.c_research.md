# Research: sources/linux/drivers/mfd/ti-lmu.c

## Purpose

This file is the TI Lighting Management Unit I2C MFD core driver. It initializes regmap and hardware enable sequencing for several LMU chips, then registers regulator, backlight, LED, and fault-monitor child devices according to variant data.

## Important APIs/Data Structures

- `struct ti_lmu_data` stores a variant's child cells, cell count, and maximum register.
- `ti_lmu_enable_hw()` drives the optional enable GPIO, delays, and performs LM3631-specific LCD enable.
- `ti_lmu_disable_hw()` is a devm cleanup action.
- MFD cell arrays describe LM3631, LM3632, LM3633, LM3695, and LM36274 children.
- `TI_LMU_DATA()` creates variant data objects.
- `ti_lmu_probe()` performs common setup.

## Control Flow

Probe retrieves OF match data, allocates `struct ti_lmu`, initializes an 8-bit I2C regmap named after the I2C ID, requests the optional enable GPIO default high, runs hardware enable sequencing using the I2C ID's driver data, registers a devm cleanup to disable hardware, initializes the blocking notifier head, stores client data, and calls `devm_mfd_add_devices()` with variant cells.

## Dependencies

The file depends on I2C, regmap, GPIO descriptors, MFD core, blocking notifier support embedded in `struct ti_lmu`, and TI LMU register definitions.

## Integration Points

Child regulator, backlight, LED, and fault-monitor drivers bind by MFD cell name and `of_compatible`. Fault-monitor and child drivers can use the parent `struct ti_lmu` notifier and regmap through I2C client data.

## Risks

The probe uses OF match data for variant data but uses the I2C ID for regmap naming and hardware enable ID; mismatched modalias and compatible could select inconsistent behavior. Enable GPIO is requested with `GPIOD_OUT_HIGH` and then set high again, so boards must model polarity correctly. LM3631-specific power-up failure aborts probe after the enable line has already been asserted, relying on devm action only after it is registered.

## Test/Build Signals

Build should resolve all LMU IDs, register maximums, and child names. Runtime signals include enable GPIO behavior, LM3631 LCD enable write, variant-specific child creation, notifier initialization, and devm cleanup pulling the enable line low on removal or probe failure after action registration.

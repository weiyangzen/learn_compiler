# Research: sources/linux/drivers/power/supply/ingenic-battery.c

## Purpose
This file implements a small platform power-supply driver for battery voltage monitoring on Ingenic JZ47xx SoCs. It exposes an IIO-backed battery as a `POWER_SUPPLY_TYPE_BATTERY`, reports current voltage, design voltage limits from firmware battery info, and derives battery health from the measured voltage relative to those design limits.

## Important APIs and Data Structures
The main state object is `struct ingenic_battery`, which stores the device, the `"battery"` IIO channel, a mutable `power_supply_desc`, the registered `power_supply`, and `power_supply_battery_info`.

The exported power-supply properties are `HEALTH`, `VOLTAGE_NOW`, `VOLTAGE_MIN_DESIGN`, and `VOLTAGE_MAX_DESIGN`. `ingenic_battery_get_property()` reads IIO processed voltage in microvolts with `iio_read_channel_processed_scale(..., 1000)` and compares it with `info->voltage_min_design_uv` and `info->voltage_max_design_uv`.

`ingenic_battery_set_scale()` is the driver-specific setup path. It reads the maximum ADC raw value and available IIO scale list, selects the smallest scale capable of covering the battery maximum voltage, and writes that scale back when multiple scale entries exist.

## Control Flow
`ingenic_battery_probe()` allocates driver state, gets the `"battery"` IIO channel, fills a `power_supply_desc`, registers `"jz-battery"`, loads firmware battery info with `power_supply_get_battery_info()`, validates both design voltage limits, then calls `ingenic_battery_set_scale()`.

At runtime, power-supply reads call `ingenic_battery_get_property()`. Voltage reads go directly to the IIO channel; health reads perform the same measurement then classify dead, overvoltage, or good.

## Dependencies
The driver depends on the platform bus, power-supply core, firmware properties, and IIO consumer APIs. Device-tree matching is through `compatible = "ingenic,jz4740-battery"`.

## Integration Points
The integration surface is the Linux power-supply class and the named IIO channel `"battery"`. Firmware must provide battery info, especially min/max design voltage. Source-local registration uses `module_platform_driver(ingenic_battery_driver)` and an OF device table.

## Risks
The scale-selection path assumes the IIO provider exposes an `IIO_AVAIL_LIST` with `IIO_VAL_FRACTIONAL_LOG2`; other formats fail probe. Health classification depends entirely on valid design voltage data. The property handler returns the IIO read return code even after setting a health value, so callers must handle read errors even if `val` was assigned.

## Test and Build Signals
Build signals visible in this source are the `module_platform_driver()` registration, `MODULE_DEVICE_TABLE(of, ...)`, and module metadata. Runtime test signals include successful registration of `"jz-battery"`, readable power-supply voltage properties, and no probe errors from missing battery info or IIO scale support. No source-local self-test is present.

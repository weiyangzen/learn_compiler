# Research: sources/linux/drivers/power/supply/max1721x_battery.c

## Purpose

This driver supports Maxim MAX17211/MAX17215 1-Wire fuel gauges. It registers one battery power supply per 1-Wire slave and reports presence, capacity, voltage, charge, time estimates, temperature, current, model name, manufacturer, and serial number.

## Important APIs and Data Structures

`struct max17211_device_info` owns the per-slave power_supply descriptor, W1 device pointer, regmap, sense resistor, and cached identification strings. The regmap is created by `devm_regmap_init_w1()` with 16-bit registers and values. Access tables allow volatile registers, nonvolatile memory, and history ranges while denying documented holes.

`max1721x_battery_get_property()` is the main power-supply callback. It uses conversion helpers equivalent to the MAX1720x family for time, percent, voltage, capacity, temperature, and current. `get_string()` reads packed two-character words from manufacturer/device string registers, and `get_sn_string()` formats three serial-number words as a 12-character hex string.

## Control Flow

The module registers a W1 family handler for family ID `0x26`. When a slave is added, `devm_w1_max1721x_add_device()` allocates state, derives a unique power_supply name from the W1 ROM ID, initializes the W1 regmap, reads RSense with a fallback to 10 mOhm, reads or derives manufacturer and device strings, reads the serial number, and registers the battery power supply.

Property reads perform direct regmap reads. Cached string properties still issue a dummy register read to detect whether the battery remains accessible before returning cached strings.

## Dependencies

The driver depends on the W1 subsystem, W1 regmap support, regmap, and the power_supply class. It is not an I2C driver; discovery is entirely through `module_w1_family()`. The code relies on Maxim register definitions embedded in the driver rather than a shared family header.

## Integration Points

The primary integration is with 1-Wire slave discovery and the power_supply class. Device names such as `max1721x-<romid>` make multiple batteries distinguishable. Thermal-zone integration is explicitly disabled through `no_thermal` because the generated names can exceed thermal-zone name limits.

## Risks

Presence reporting appears easy to misread because it returns false when the status register has the battery-present bit set, based on the current expression. String extraction assumes the device stores big-endian character pairs in 16-bit words. Current depends on RSense calibration, with a fallback that may be wrong for the board. W1 bus errors are surfaced as property-read failures except for presence handling.

## Test and Build Signals

Build requires W1, W1 regmap, regmap, and power_supply support. Runtime signals are slave detection under family `0x26`, successful regmap initialization, `RSense` logging, populated manufacturer/device/serial strings, and a registered per-ROM-ID battery. Testing should include absent or inaccessible battery behavior, string fallback for empty NVMEM strings, and current/capacity scaling with known RSense values.

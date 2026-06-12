# Research: sources/linux/drivers/hwmon/pmbus/xdpe152c4.c

## Purpose
This is a compact PMBus hwmon driver for Infineon XDPE152C4 and XDPE15284 multiphase digital VR controllers. It declares fixed two-page linear PMBus telemetry capabilities and delegates runtime behavior to the PMBus core.

## Important APIs/Data Structures
- `XDPE152_PAGE_NUM` fixes the page count at two.
- `xdpe152_info` defines linear data formats for VIN, VOUT, temperature, input/output current, and power.
- Page 0 includes VIN, VOUT, IIN, IOUT, TEMP, TEMP2, POUT, PIN, and status flags; page 1 omits temperature input and temperature status.
- I2C and OF match tables bind `xdpe152c4` and `xdpe15284`.

## Control Flow
Probe duplicates `xdpe152_info` with `devm_kmemdup()` and calls `pmbus_do_probe()`. There are no device-specific reads or callbacks; all telemetry access is standard PMBus based on the declared formats and capability flags.

## Dependencies
The file depends on I2C, PMBus core support, kernel module infrastructure, and OF matching when used from device tree.

## Integration Points
Integration is through PMBus `pmbus_do_probe()`, with the I2C driver exposing PMBus-derived hwmon attributes for each page.

## Risks
The driver assumes a fixed two-page layout and fixed linear formats, so unsupported firmware configurations or derivative chips may expose inaccurate or missing attributes. There is no probe-time device verification beyond I2C/OF matching.

## Test/Build Signals
Build should confirm namespace import and module registration. Runtime tests should check both supported IDs, two pages of hwmon attributes, page 0 temperature/TEMP2 visibility, and standard PMBus read failures propagating correctly.

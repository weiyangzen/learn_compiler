# Research: sources/linux/drivers/hwmon/pmbus/stpddc60.c

## Purpose
This driver supports the ST STPDDC60 controller and BMR481 alias. It maps nonstandard VOUT readings and limit programming into PMBus hwmon attributes.

## Important APIs/Data Structures
Constants define manufacturer VOUT and offset registers. `stpddc60_info` advertises one page of voltage, input, temperature, current, and power features. Helpers `stpddc60_get_offset()` and `stpddc60_adjust_linear()` convert user-facing limits into hardware-specific encodings.

## Control Flow
`stpddc60_probe()` verifies SMBus byte/block support, reads and matches `PMBUS_MFR_MODEL`, attaches custom read/write callbacks, calls `pmbus_do_probe()`, then marks OV/UV VOUT fault limits for update. The read-byte callback forces VOUT mode to linear. The read-word callback maps `READ_VOUT` to a manufacturer register and strips LINEAR11 exponent bits. The write-word callback programs VOUT limits as offsets relative to commanded VID and adjusts other limits to the hardware's fixed exponent.

## Dependencies
It depends on I2C SMBus access, PMBus core callback fallback, Linux clamp/division helpers, and manufacturer model strings.

## Integration Points
I2C ids `stpddc60` and `bmr481` bind this driver. It integrates with the core by overriding `PMBUS_VOUT_MODE`, `READ_VOUT`, OV/UV limit reads, and selected limit writes.

## Risks
The VOUT mode override intentionally differs from the real command format, so conversion depends on the callback set being active. Limit writes are approximate offset calculations in 50 mV steps.

## Test/Build Signals
Runtime validation should confirm model matching, VOUT sysfs readings, OV/UV limit readback/update behavior, and fixed-exponent writes for VIN, temperature, IOUT, and POUT limits.

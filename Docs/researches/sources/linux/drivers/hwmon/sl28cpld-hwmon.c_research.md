# Research: sources/linux/drivers/hwmon/sl28cpld-hwmon.c

## Purpose

This file implements a small platform hwmon driver for the Kontron SL28 CPLD fan monitor. It exposes one fan speed input.

## Important APIs and Data Structures

`struct sl28cpld_hwmon` stores the parent regmap and child register offset. `sl28cpld_hwmon_read()` reads `offset + FAN_INPUT`, interprets bit 7 as an x8 scale flag, extracts the seven-bit fan counter value, and converts it to RPM assuming a one-second counter period and two pulses per revolution.

## Control Flow

Probe requires a parent device, allocates driver state, gets the parent regmap, reads the child `reg` property into `offset`, and registers a hwmon device named `sl28cpld_hwmon`. The single hwmon read callback handles `hwmon_fan_input`; unsupported attributes return `-EOPNOTSUPP`.

## Dependencies

The driver depends on platform devices, device properties, regmap, bitfield helpers, and the hwmon info API.

## Integration Points

Device-tree matching uses compatible `kontron,sl28cpld-fan`. The driver expects to be instantiated as a child of a regmap-providing SL28 CPLD parent device and uses the child's `reg` property as the fan register block offset.

## Risks

No validation is performed on the `reg` offset beyond the property read succeeding, so an incorrect device-tree node can read the wrong CPLD register. The conversion assumes exactly two pulses per revolution and a 1000 ms counter period. The unscaled path uses the whole register value unless the x8 flag is set; this is safe only because the flag is absent, but future status bits would contaminate RPM.

## Test and Build Signals

Build requires regmap and hwmon. Runtime tests should verify missing parent and missing regmap failures, missing `reg` failure, scaled and unscaled fan conversions, OF matching, and propagation of `regmap_read()` errors.

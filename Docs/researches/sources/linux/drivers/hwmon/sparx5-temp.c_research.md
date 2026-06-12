# Research: sources/linux/drivers/hwmon/sparx5-temp.c

## Purpose

This file implements a platform hwmon driver for the Microchip Sparx5 SoC temperature sensor. It exposes one temperature input and registers it as usable by thermal zones.

## Important APIs and Data Structures

`struct s5_hwmon` stores the MMIO base and enabled clock. Register definitions cover control, configuration, and status registers. `s5_temp_enable()` programs the cycle field from the clock rate in MHz and sets the enable bit. `s5_read()` reads `TEMP_STAT`, checks the valid bit, extracts the 12-bit raw temperature, and converts it with the documented formula to millidegrees Celsius.

## Control Flow

Probe allocates state, maps the first platform resource, gets and enables the clock, enables the temperature sensor, and registers hwmon with `HWMON_C_REGISTER_TZ` and `temp1_input`. Reads return `-EAGAIN` until the status valid bit is set.

## Dependencies

The driver depends on platform devices, OF matching, devm MMIO mapping, clocks, bitfield helpers, and the hwmon info API.

## Integration Points

Device-tree matching uses compatible `microchip,sparx5-temp`. The hwmon chip channel advertises thermal-zone registration support, allowing thermal framework consumers to read through hwmon.

## Risks

The cycle field is derived from `clk_get_rate() / USEC_PER_SEC`; unexpected clock rates or zero rates can program an invalid sampling period. There is no polling or wait in the read path, so early consumers must handle `-EAGAIN`. Only one sensor instance is modeled.

## Test and Build Signals

Build requires platform, clock, MMIO, OF, and hwmon support. Tests should cover missing MMIO resource, missing clock, valid-bit handling, conversion formula around low/mid/high raw values, DT matching, and thermal-zone registration metadata.

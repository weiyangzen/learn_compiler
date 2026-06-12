# Research: sources/linux/drivers/platform/x86/x86-android-tablets/vexia_atla10_ec.c

## Purpose
This file implements an I2C power-supply class driver for the embedded controller on the 9V Vexia EDU ATLA 10 tablet. It exposes battery state through standard Linux power-supply properties because the DSDT ACPI battery device is unusable with PCI-enumerated LPSS controllers.

## Important APIs/Data Structures
The main data structures are packed EC response layouts `struct atla10_ec_battery_state` and `struct atla10_ec_battery_info`, plus driver state `struct atla10_ec_data`. The driver registers `atla10_ec_psy_desc` with properties such as status, capacity, charge/current/voltage, temperature, design charge, design voltage, presence, and technology.

## Control Flow
`atla10_ec_probe()` allocates driver state, initializes the mutex and delayed work, reads static battery info with command `0x88`, and registers the `atla10_ec_battery` power supply. Property reads take `update_lock`, refresh cached state via command `0x87` when older than five seconds, convert little-endian EC fields into power-supply units, clamp a known full-battery `charge_now` bug, and return the requested property. External power changes schedule delayed work to invalidate the cache and emit `power_supply_changed()` after a short stabilization delay.

## Dependencies
The driver depends on I2C SMBus block reads, devm managed allocation, mutex and delayed-work helpers, the power-supply subsystem, jiffies timing, little-endian conversion helpers, and standard ACPI battery status bit meanings.

## Integration Points
`other.c` instantiates this I2C client for the Vexia EDU ATLA 10 9V board. Other charger/power-source supplies can trigger its `external_power_changed` callback through the power-supply core, and userspace reads the resulting sysfs battery attributes.

## Risks
`atla10_ec_cmd()` requires the SMBus block length to exactly match the packed structure size; firmware changes or transient I2C errors return `-EIO`. The cached state can be stale for up to five seconds. The current sign is inferred from status bits, so inconsistent EC status can report misleading current direction. Temperature conversion divides EC centi-degrees by 10 for power-supply deci-degree units and assumes the EC encoding is stable.

## Test/Build Signals
Build coverage requires I2C and power-supply APIs. Runtime tests should verify probe reads command `0x88`, all sysfs properties return plausible units, discharging current is negative, cache invalidation follows charger events, repeated reads avoid excessive I2C traffic within the update interval, and malformed block lengths produce clear probe or property-read errors.

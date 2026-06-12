# Research: sources/linux/drivers/thermal/loongson2_thermal.c

## Purpose
`loongson2_thermal.c` implements Loongson-2 thermal sensor support for LS2K1000 and LS2K2000. It reads SoC-specific temperature output registers, programs low/high hardware trip thresholds, handles alarm interrupts, and registers one OF thermal zone.

## Important APIs and Data Structures
`struct loongson2_thermal_chip_data` selects sensor index and flags, including the LS2K2000 separate output register flag. `struct loongson2_thermal_data` stores control/output MMIO pointers and match data. Thermal ops differ by SoC: `loongson2_2k1000_get_temp()` reads `LOONGSON2_THSENS_OUT_REG`; `loongson2_2k2000_get_temp()` reads the second resource and applies a different formula. `.set_trips` is shared.

## Control Flow
Probe matches chip data, maps the control resource, optionally maps a second output resource, obtains an IRQ, clears/enables interrupt status, disables thresholds initially, and tries thermal OF zone IDs 0 through 3 until one registers. It then requests a threaded IRQ and adds hwmon sysfs. Set-trip callbacks convert millidegrees to Celsius, clamp thresholds, and write low/high control registers. The IRQ thread acknowledges both interrupt bits and asks the thermal zone to update.

## Dependencies
The driver depends on platform MMIO resources, OF/device property match data, interrupts, thermal OF, `thermal_hwmon.h`, and unit macros such as `MILLI`, `KILO`, and `HECTO`.

## Integration Points
Device tree thermal zones select a sensor ID in the attempted range. Hardware trip programming is driven by the thermal framework's `.set_trips` callback. Alarm IRQs feed back into `thermal_zone_device_update()`.

## Risks
Probe loops over zone IDs using one shared data object, so only the first available zone is used. The threshold clamp calls use Celsius inputs and hard-coded -40/125 bounds. The LS2K1000 and LS2K2000 formulas are not interchangeable, making match data correctness important. The interrupt status is acknowledged with a write before and during IRQ handling.

## Test and Build Signals
Build coverage needs Loongson OF compatibles, interrupt support, and thermal OF. Runtime success includes one registered thermal zone, hwmon sysfs, functioning set-trip register writes, and IRQ-driven thermal updates. Failure signals include missing resources, missing IRQ, no matching OF thermal zone, and threaded IRQ request errors.

# Research: sources/linux/drivers/thermal/imx91_thermal.c

## Purpose
This driver supports the NXP i.MX91 TMU, including trim programming, periodic measurement setup, threshold interrupts, runtime PM, and thermal-of/hwmon exposure.

## Important APIs/Data Structures
`struct imx91_tmu` stores the MMIO base, clock, device pointer, and thermal zone. Thermal ops are `imx91_tmu_get_temp()`, `imx91_tmu_change_mode()`, and `imx91_tmu_set_trips()`. Conversion helpers translate between hardware 1/64 C units and millicelsius.

## Control Flow
Probe maps registers, obtains an enabled clock, disables/stops TMU, writes trim values from `trim1`/`trim2` nvmem or defaults, configures divider, power-up delay, resolution, periodic measurement frequency, enables TMU, enables runtime PM, registers thermal zone 0, adds hwmon sysfs, requests a threaded IRQ, and runtime-suspends. Mode changes resume/suspend the device and start/stop measurement. `set_trips` programs comparator 1 for the high threshold; the IRQ handler clears/disables the comparator and the thread updates the zone.

## Dependencies
The file depends on clocks, nvmem, MMIO, interrupts, runtime PM, bitfield helpers, units macros, thermal-of, and local hwmon helpers.

## Integration Points
The compatible string is `"fsl,imx91-tmu"`. Thermal core calls `set_trips` for interrupt-assisted threshold handling and `change_mode` when enabling or disabling the zone.

## Risks
Fallback trim values preserve operation but may reduce accuracy. Divider calculation assumes a clock fast enough for a 4 MHz conversion clock and fails if the divisor exceeds hardware limits. High trip values at or above the hardware limit are rejected.

## Test/Build Signals
Build with PM runtime, nvmem, clock, interrupt, and thermal support. Runtime signals include a registered zone and hwmon entry, valid runtime suspend/resume transitions, successful threshold IRQ updates, and no divider-limit probe failure.

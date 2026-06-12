# Research: sources/linux/drivers/thermal/spear_thermal.c

## Purpose
Implements a simple ST SPEAr thermal sensor driver. It enables a clock and sensor flags from device tree, registers a tripless thermal zone, reads a 7-bit temperature value as degrees Celsius, and disables/enables hardware across remove and suspend/resume.

## Important APIs/data structures
- `struct spear_thermal_dev` stores MMIO base, clock, and enable flags.
- Thermal op `thermal_get_temp()` reads the sensor register and reports milli-Celsius.
- Probe/remove functions: `spear_thermal_probe()` and `spear_thermal_exit()`.
- PM callbacks: `spear_thermal_suspend()` and `spear_thermal_resume()`.

## Control flow
- Probe requires a DT node and `st,thermal-flags`, allocates state, maps MMIO, gets/enables the clock, writes enable flags, registers a tripless zone named `spear_thermal`, enables the zone, and stores the thermal zone as driver data.
- Temperature reads mask the register with `0x7f` and multiply by 1000.
- Suspend clears configured flag bits and disables the clock. Resume enables the clock and restores flag bits.
- Remove unregisters the thermal zone, clears flags, and disables the clock.

## Dependencies
- Linux platform/OF, MMIO, clocks, and thermal tripless-zone registration.
- Device-tree compatible: `st,thermal-spear1340`.
- DT property `st,thermal-flags` is mandatory.

## Integration points
- Exposes a thermal zone named `spear_thermal` without built-in trips.
- Relies on platform data from device tree for sensor enable bits.
- PM hooks integrate with system suspend/resume.

## Risks
- No calibration or range checking beyond the 7-bit mask.
- No hwmon sysfs helper and no OF thermal-zone registration.
- Clock is enabled with `clk_enable()` rather than prepare-enable in probe/resume, assuming prior preparation or clock implementation tolerance.
- Missing `st,thermal-flags` aborts probe.

## Test/build signals
- Build is controlled by the top-level thermal Makefile/Kconfig entry for SPEAr thermal support.
- Probe logs DT property failure, clock failures, registration failures, and the MMIO base when loaded.
- Runtime validation is a readable tripless thermal zone and suspend/resume logs with temperature reads still working afterward.

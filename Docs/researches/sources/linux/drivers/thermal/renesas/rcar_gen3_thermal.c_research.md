# Research: sources/linux/drivers/thermal/renesas/rcar_gen3_thermal.c

## Purpose
Implements the Renesas R-Car Gen3/Gen4 and RZ/G2 THS thermal sensor driver. It reads fuse or fallback calibration data, computes per-sensor linear conversion coefficients, registers OF thermal zones, programs high/low trip interrupts when IRQs are available, and reinitializes sensors after resume.

## Important APIs/data structures
- `struct rcar_gen3_thermal_priv` holds all TSC instances, thermal ops, calibration PTAT data, shared threshold point, and SoC match information.
- `struct rcar_gen3_thermal_tsc` represents one thermal sensor controller and stores MMIO base, thermal zone, coefficients, and THCODE values.
- Fuse descriptors: `struct rcar_gen3_thermal_fuse_info`, `struct rcar_gen3_thermal_fuse_default`, and `struct rcar_thermal_info`.
- Conversion helpers: `rcar_gen3_thermal_get_temp()` and `rcar_gen3_thermal_mcelsius_to_temp()`.
- Trip/IRQ paths: `rcar_gen3_thermal_set_trips()` and `rcar_gen3_thermal_irq()`.
- Lifecycle functions: `rcar_gen3_thermal_probe()`, `rcar_gen3_thermal_remove()`, and `rcar_gen3_thermal_resume()`.

## Control flow
- Probe allocates private state, copies thermal ops, reads SoC match data, optionally disables `set_trips` when IRQ request fails, enables runtime PM, maps up to `TSC_MAX_NUM` resources, reads fuse calibration or fallback defaults, computes shared coefficients, initializes each TSC, registers each thermal zone, and adds hwmon sysfs.
- Fuse handling checks `REG_GEN3_THSCP` validity bits, then either reads PTAT/THCODE values from hardware fuse registers or installs per-SoC fallback pseudo values.
- Temperature reads choose below/above coefficient sets based on the raw register relative to `thcode[1]`, compute deci-Celsius while avoiding overflow, then report milli-Celsius with SoC adjustment.
- `set_trips()` converts thermal framework low/high milli-Celsius thresholds into raw compare values and programs `REG_GEN3_IRQTEMP1/2` plus the IRQ mask.
- The threaded IRQ handler clears per-TSC IRQ status and notifies each registered thermal zone with nonzero status.
- Resume reruns the per-TSC hardware initialization sequence.

## Dependencies
- Linux thermal OF registration, hwmon helper, IRQ, MMIO, OF match data, platform resources, and runtime PM.
- Device tree must provide one MMIO resource per TSC and may provide two IRQs.
- SoC-specific compatible entries select scale, adjustment values, and fuse/default tables.

## Integration points
- Matches `renesas,r8a774*`, `renesas,r8a779*` Gen3/Gen4 thermal compatibles.
- Registers one thermal zone per mapped TSC index.
- Adds hwmon sysfs through `thermal_add_hwmon_sysfs()` with devm cleanup action.
- Thermal framework uses `set_trips` only when IRQ resources were successfully requested.

## Risks
- If calibration fuses are absent or invalid, fallback constants are used; this keeps the driver working but may reduce accuracy.
- The coefficient math is sensitive to fuse values and division denominators.
- IRQ request failure intentionally falls back by disabling `set_trips`, reducing interrupt-driven responsiveness.
- Runtime PM calls use `pm_runtime_get_sync()` without local error checking in probe.

## Test/build signals
- Build is controlled by `CONFIG_RCAR_GEN3_THERMAL`.
- Probe logs `No calibration values fused` when using defaults and `Sensor N: Loaded` for registered zones.
- Runtime validation includes sane temperature readings per TSC, hwmon entries, trip IRQs triggering thermal-zone updates, and resume preserving operation.

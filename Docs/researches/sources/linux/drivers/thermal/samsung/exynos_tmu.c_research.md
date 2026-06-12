# Research: sources/linux/drivers/thermal/samsung/exynos_tmu.c

## Purpose
Implements the Samsung Exynos Thermal Management Unit driver for multiple Exynos SoC generations. It initializes TMU calibration/control registers, converts raw temperature codes using one- or two-point trimming, registers a thermal zone, programs low/high/critical trip thresholds, handles interrupts, supports thermal emulation when enabled, and manages clocks/regulators across lifecycle and suspend/resume.

## Important APIs/data structures
- `enum soc_type` enumerates supported Exynos TMU hardware families.
- `struct exynos_tmu_data` stores MMIO bases, IRQ, SoC type, locks, clocks, calibration values, zone pointer, enabled state, and SoC-specific function pointers.
- Calibration/conversion helpers: `sanitize_temp_error()`, `temp_to_code()`, and `code_to_temp()`.
- Generic lifecycle helpers: `exynos_tmu_initialize()`, `exynos_thermal_zone_configure()`, `exynos_tmu_control()`, and `exynos_map_dt_data()`.
- SoC-specific threshold/control/read functions for Exynos4210, 4412/5250/5420/5260, 5433, and Exynos7.
- Thermal ops: `exynos_get_temp()`, `exynos_set_trips()`, and optional `exynos_tmu_set_emulation()`.
- IRQ and PM: `exynos_tmu_threaded_irq()`, `exynos_tmu_suspend()`, and `exynos_tmu_resume()`.

## Control flow
- Probe allocates data, enables an optional `vtmu` regulator, maps DT resources and SoC callbacks, prepares clocks, enables `tmu_sclk` for newer SoCs, initializes hardware/calibration, registers thermal zone ID 0, configures the critical trip threshold, requests the shared threaded IRQ, and enables TMU operation.
- `exynos_map_dt_data()` parses IRQ/resource data and fills the callback table and calibration defaults based on OF match data.
- Initialization enables clocks under mutex, verifies TMU status, calls the SoC-specific initializer to load trim data and threshold defaults, clears pending IRQs, then disables clocks.
- Temperature reads reject calls before enable, enable the clock under lock, read the SoC-specific current temperature code, convert it to milli-Celsius, and disable the clock.
- Trip programming enables/disables low and high threshold IRQs depending on framework sentinel values and converts milli-Celsius thresholds to TMU codes.
- IRQ handling updates the thermal zone and clears pending hardware interrupt bits.
- Suspend disables TMU; resume reinitializes and reenables it.

## Dependencies
- Linux thermal OF, platform/OF address and IRQ parsing, clocks, optional regulator, IRQ threading, MMIO, and optional `CONFIG_THERMAL_EMULATION`.
- Device-tree compatibles select SoC-specific behavior and may include secondary triminfo resource/clock for Exynos5420 external triminfo.
- Uses Exynos thermal dt-binding trimming constants.

## Integration points
- Matches `samsung,exynos*-tmu` compatibles and registers platform driver `exynos-tmu`.
- Thermal framework obtains current temperature, trip programming, and optional emulated temperature through `exynos_sensor_ops`.
- Critical trip comes from the thermal zone; missing critical trip is fatal except for a special Exynos5433 case.
- TMU interrupt line is shared and threaded, with thermal-zone update as the policy trigger.

## Risks
- Many SoC-specific register layouts are multiplexed through callback tables; wrong compatible data would program wrong offsets or bit positions.
- Calibration fallback sanitizes invalid trim values, but bad efuse/default values affect all conversions.
- Some hardware lacks true critical handling; the driver emulates urgency with normal interrupts.
- Clock enable/disable and mutex sequencing are central to safe MMIO access.
- Exynos4210 rejects current-temperature codes outside 75..175 as invalid.

## Test/build signals
- Build is controlled by `CONFIG_EXYNOS_THERMAL`.
- Probe logs missing IRQ/resources/clocks, initialization failure, thermal-zone registration failure, critical-trip configuration failure, and IRQ request failure.
- Runtime validation includes enabled TMU state, valid temperature reads, trip IRQs causing thermal-zone updates, critical trip programming, optional emulation behavior, and suspend/resume reinitialization.

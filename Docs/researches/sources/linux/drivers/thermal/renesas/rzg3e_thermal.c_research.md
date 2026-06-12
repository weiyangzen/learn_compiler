# Research: sources/linux/drivers/thermal/renesas/rzg3e_thermal.c

## Purpose
Implements the Renesas RZ/G3E/RZ/T2H TSU thermal driver. It powers a single-scan temperature sensor, reads calibration from either syscon or secure monitor calls, converts between 12-bit sensor codes and milli-Celsius, supports hardware comparison trip interrupts, and uses runtime PM with autosuspend.

## Important APIs/data structures
- `struct rzg3e_thermal_info` supplies chip-specific trim retrieval and calibration temperature endpoints.
- `struct rzg3e_thermal_priv` stores MMIO base, device, thermal zone, reset control, match info, trim values, and a mutex.
- Power helpers: `rzg3e_thermal_power_on()` and `rzg3e_thermal_power_off()`.
- Conversion helpers: `rzg3e_thermal_code_to_temp()` and `rzg3e_thermal_temp_to_code()`.
- Thermal ops: `rzg3e_thermal_get_temp()` and `rzg3e_thermal_set_trips()`.
- IRQ handlers: `rzg3e_thermal_irq()` and `rzg3e_thermal_irq_thread()`.
- Trim readers: `rzg3e_thermal_get_syscon_trim()` and `rzg3e_thermal_get_smc_trim()`.

## Control flow
- Probe allocates state, initializes the mutex, maps MMIO, loads trim values through match data, validates calibration, checks clock rate, obtains/deasserts optional reset, requests the named `adcmpi` IRQ, enables runtime PM with autosuspend, powers the device, registers thermal zone ID 0, requests the threaded IRQ, adds hwmon sysfs, and autosuspends.
- Runtime resume powers the sensor, clears interrupts, configures average mode with eight samples, validates single-scan mode, and waits for idle conversion state.
- `get_temp()` resumes the device, locks hardware access, clears previous conversion status, starts a single conversion, polls completion, reads the averaged 12-bit code, clears completion, converts to milli-Celsius, and autosuspends.
- `set_trips()` requires `low < high`, resumes the device, converts thresholds to codes, disables comparison while reconfiguring, writes low/high limit registers, enables averaged comparison and compare IRQ, triggers a conversion, and autosuspends.
- Hard IRQ checks compare status, clears and masks compare interrupts, and wakes the thread; the threaded handler notifies the thermal zone.
- System suspend powers off active hardware and asserts reset; resume deasserts reset and powers on only if runtime PM says the device is active.

## Dependencies
- Linux thermal OF, hwmon helper, runtime PM, reset, clock, syscon/regmap, ARM SMCCC, IRQ, MMIO polling, and mutex guard cleanup support.
- Device-tree compatibles `renesas,r9a09g047-tsu` and `renesas,r9a09g077-tsu` choose syscon or SMC trim access.

## Integration points
- Registers one thermal zone with `.get_temp` and `.set_trips`.
- Hardware comparison interrupt is integrated with thermal framework trip updates.
- Calibration can come from a `renesas,tsu-trim` syscon phandle or secure firmware SMC service.
- Adds hwmon sysfs with a warning-only failure path.

## Risks
- Invalid trim values abort probe; secure firmware or syscon DT must be correct.
- `set_trips()` returns `-EINVAL` if the framework passes non-window thresholds where `low >= high`.
- Power sequencing and scan mode are datasheet-sensitive.
- Autosuspend means all conversion/trip paths must correctly resume and put the device.

## Test/build signals
- Build is controlled by `CONFIG_RZG3E_THERMAL`.
- Probe logs invalid calibration, low clock rate, thermal-zone registration failure, IRQ request failure, or successful registration.
- Runtime validation includes single-conversion reads, compare IRQs triggering `THERMAL_TRIP_VIOLATED`, autosuspend/resume behavior, and system suspend/resume reset recovery.

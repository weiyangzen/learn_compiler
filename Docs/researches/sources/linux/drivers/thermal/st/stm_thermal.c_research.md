# Research: sources/linux/drivers/thermal/st/stm_thermal.c

## Purpose
Implements the STMicroelectronics STM32 digital thermal sensor driver. It configures calibration and sampling, reads factory sensor coefficients, converts measured period counts to milli-Celsius, registers a thermal zone with programmable low/high trips, handles interrupts, exposes hwmon sysfs, and supports suspend/resume.

## Important APIs/data structures
- `struct stm_thermal_sensor` stores device, thermal zone, mode, clock, trip-enable flags, IRQ, MMIO base, and factory calibration values `t0`, `fmt0`, and `ramp_coeff`.
- Power/calibration helpers: `stm_sensor_power_on()`, `stm_sensor_power_off()`, `stm_thermal_prepare()`, `stm_thermal_calibration()`, and `stm_thermal_read_factory_settings()`.
- IRQ helpers: `stm_register_irq()`, `stm_enable_irq()`, `stm_disable_irq()`, and `stm_thermal_irq_handler()`.
- Conversion/trip helpers: `stm_thermal_get_temp()`, `stm_thermal_calculate_threshold()`, and `stm_thermal_set_trips()`.
- PM callbacks: `stm_thermal_suspend()` and `stm_thermal_resume()`.

## Control flow
- Probe validates OF, allocates state, maps MMIO, gets `pclk`, disables/clears interrupts, prepares calibration state, powers on continuous measurement, registers thermal zone ID 0, registers the IRQ, enables IRQs, adds hwmon sysfs, and stores platform data.
- Preparation enables the clock, reads factory settings, and configures prescaler, reference clock, sampling time, calibration mode, and trigger selection.
- Power-on sets enable, polls ready, starts continuous measurement, and marks mode enabled. Power-off clears start, waits, clears enable, polls not-ready, and marks disabled.
- Temperature reads require enabled mode, poll for a nonzero measured-frequency register, compute PTAT frequency from clock rate and sampling time, then convert frequency to milli-Celsius using factory coefficients.
- `set_trips()` converts low/high trip temperatures to hardware threshold sample counts, stores enable flags, and writes threshold fields; the IRQ enable helper maps the flags to hardware interrupt bits.
- IRQ handler updates the thermal zone, reenables IRQs based on current flags, and acknowledges all DTS IRQs.
- Resume repeats preparation and power-on, updates the zone, and reenables IRQs.

## Dependencies
- Linux thermal OF, hwmon helper, platform MMIO, IRQ threading, clocks, polling helpers, units constants, and PM sleep ops.
- Device-tree compatible: `st,stm32-thermal`.

## Integration points
- Registers platform driver `stm_thermal`.
- Thermal framework uses `.get_temp` and `.set_trips`; hwmon sysfs mirrors the zone temperature.
- Hardware low/high threshold IRQs trigger thermal-zone updates.

## Risks
- Factory values `fmt0` and `ramp_coeff` must be nonzero or probe fails.
- Threshold calculation divides by derived frequency; out-of-range trip temperatures can produce invalid zero thresholds.
- The interrupt enable logic maps low/high flags to hardware threshold bits in a non-obvious way.
- Probe error paths after power-on do not explicitly power off in all failures.

## Test/build signals
- Build is controlled by `CONFIG_STM32_THERMAL`.
- Probe logs factory-setting failures, prepare/power-on errors, zone registration failure, IRQ registration failure, hwmon failure, and successful initialization.
- Runtime validation includes temperature reads while enabled, trip programming and IRQ delivery, hwmon sysfs, and suspend/resume preserving measurement.

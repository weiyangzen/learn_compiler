# Research: sources/linux/drivers/hwmon/pwm-fan.c

## Purpose
This platform driver controls PWM-driven fans and exposes PWM control plus optional tachometer RPM readings through hwmon. It can also register as a thermal cooling device and coordinate an optional fan regulator.

## Important APIs/Data Structures
- `struct pwm_fan_ctx` holds PWM state, regulator state, tachometer IRQs, RPM timer, cooling levels, hwmon channel info, and startup/shutdown policy.
- `struct pwm_fan_tach` stores one tachometer IRQ, pulse counter, and computed RPM.
- `__set_pwm()`, `pwm_fan_power_on()`, and `pwm_fan_power_off()` implement duty-cycle and regulator transitions.
- `sample_timer()` converts counted tach pulses into RPM once per second.
- Thermal cooling callbacks map cooling states to configured PWM levels.

## Control Flow
Probe acquires PWM and optional `fan` regulator, initializes PWM state, reads `cooling-levels`, powers the fan initially at the maximum configured PWM, sets cleanup action, counts tachometer IRQs, allocates dynamic hwmon channel tables, requests tach interrupts, starts the RPM timer if needed, reads startup/shutdown properties, registers hwmon, and optionally registers a thermal cooling device. Hwmon writes update PWM or enable mode; thermal writes set PWM from cooling levels. Cleanup, shutdown, suspend, and resume drive the fan to the configured policy.

## Dependencies
The file depends on platform devices, PWM framework, optional regulator framework, IRQs, timers, device properties, hwmon, thermal framework, and PM sleep helpers.

## Integration Points
Device-tree compatible `pwm-fan` binds the driver. Hwmon exposes `pwm1` and optional `fan*_input`; thermal integration uses `devm_thermal_of_cooling_device_register()`. Firmware properties include `cooling-levels`, `pulses-per-revolution`, `fan-shutdown-percent`, `fan-stop-to-start-percent`, and `fan-stop-to-start-us`.

## Risks
Initial probe sets the fan to maximum PWM, which is safe for cooling but can surprise systems expecting deferred control. RPM accuracy depends on valid `pulses-per-revolution` and interrupt behavior. Power-off behavior varies by enable mode and regulator availability. Startup boost timing/duty must be configured carefully for fans that stall at low duty cycles.

## Test/Build Signals
Build should cover configurations with and without thermal support. Runtime tests should exercise PWM sysfs writes, enable modes 0-3, regulator enable/disable, tach RPM calculations, invalid zero pulses-per-revolution, cooling-level state changes, suspend/resume, and shutdown percent behavior.

# Research: sources/linux/drivers/hwmon/gpio-fan.c

## Purpose

This platform driver controls simple fans wired to GPIO lines and exposes them through hwmon sysfs. It can also report an alarm GPIO, register as a thermal cooling device, and manage an optional fan regulator through runtime PM.

## Important APIs/Data Structures

- `struct gpio_fan_data` stores control GPIO descriptors, speed-map entries, current and resume speed indexes, manual-control flag, alarm GPIO, work item, cooling device, and regulator.
- `struct gpio_fan_speed` maps a reported RPM to a GPIO control value.
- Manual sysfs attributes expose `pwm1`, `pwm1_enable`, `pwm1_mode`, `fan1_input`, `fan1_target`, `fan1_min`, `fan1_max`, and optional `fan1_alarm`.
- `gpio_fan_cool_ops` maps thermal cooling states directly to speed-map indexes.

## Control Flow

- `gpio_fan_probe()` parses device-tree data, requests the optional regulator, initializes control GPIOs if present, registers cleanup, registers hwmon attributes, configures alarm IRQ handling, enables runtime PM, and registers an optional thermal cooling device.
- Device-tree parsing reads optional `alarm-gpios`, unnamed control GPIOs, and the `gpio-fan,speed-map` array of RPM/control-value pairs.
- `set_fan_speed()` handles runtime PM transitions when moving between off and nonzero speeds, writes GPIO bits, and updates `speed_index`.
- Sysfs writes validate PWM/RPM input, require `pwm_enable`, convert PWM or RPM into a speed-map index, and update GPIOs under `lock`.
- Alarm IRQs schedule work that sends sysfs notification and a `KOBJ_CHANGE` uevent.

## Dependencies

- GPIO descriptor APIs, OpenFirmware property parsing, platform driver APIs, hwmon group registration, thermal cooling APIs, runtime PM, regulators, IRQs, and workqueues.
- A valid device-tree `gpio-fan,speed-map` is required when control GPIOs exist.

## Integration Points

- Compatible string is `gpio-fan`.
- hwmon name is `gpio_fan`; attribute visibility depends on whether alarm and control GPIOs exist.
- Thermal framework integration uses `devm_thermal_of_cooling_device_register()` with the same speed indexes exposed through hwmon.
- Runtime PM enables/disables the optional `fan` regulator when speed crosses between zero and active.

## Risks

- The checked-out source contains duplicated tokens around `pwm1_enable_store()` and `gpio_fan_stop()`, which are build-risk signals in this snapshot.
- `fan_alarm_irq_handler()` returns `IRQ_NONE` after scheduling work even though it handled the IRQ; shared IRQ behavior needs attention.
- Speed-map order matters because PWM and RPM conversion choose indexes by map position and first RPM greater than or equal to the request.
- Shutdown and suspend set speed to zero; boards that require fail-safe full speed on shutdown would need different policy.

## Test/Build Signals

- Build should catch the duplicated-token syntax issues present in this file snapshot.
- Device-tree tests should cover alarm-only nodes, control-GPIO nodes, invalid odd-length speed maps, and valid speed maps.
- Runtime tests should verify regulator enable on nonzero speed, disable at speed zero, thermal state changes, and sysfs notification on alarm GPIO edges.
- Sysfs tests should verify manual-control gating through `pwm1_enable` and conversion between `pwm1`, `fan1_target`, and `fan1_input`.

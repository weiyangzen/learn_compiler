# Research: sources/linux/drivers/hwmon/axi-fan-control.c

## Purpose
This platform hwmon driver supports the Analog Devices AXI Fan Control HDL core. It exposes fan RPM, fan fault, PWM duty, system monitor temperature, and automatic PWM temperature threshold attributes backed by memory-mapped core registers.

## Important APIs and Data Structures
`struct axi_fan_control_data` contains the MMIO base, registered hwmon device, input clock rate, IRQ, pulses per revolution, and interrupt-derived state flags. Register definitions cover reset, PWM width/period, tach measurement/period/tolerance, temperature, auto-point thresholds, and IRQ state.

The main callbacks are `axi_fan_control_read()`, `axi_fan_control_write()`, `axi_fan_control_read_labels()`, and `axi_fan_control_is_visible()`. Extra threshold attributes use `SENSOR_DEVICE_ATTR_RW()` and a custom attribute group.

## Control Flow
Probe resolves OF match data, maps MMIO, enables the clock, checks HDL core major version, reads `pulses-per-revolution`, enables relevant IRQs, brings the core out of reset, registers the hwmon device with info plus threshold groups, gets the platform IRQ, and registers a threaded IRQ handler.

Reads convert tach period to RPM using clock rate and PPR, convert PWM width/period to 0-255, expose and clear a latched fan fault, and convert raw temperature to milli-Celsius. PWM writes clamp 0-255 and program `ADI_REG_PWM_WIDTH`. Threshold attributes convert between raw core threshold format and milli-Celsius.

The IRQ handler tracks whether a PWM change was hardware temperature-driven or userspace-driven, schedules tach parameter updates after new measurements for software changes, notifies hwmon on hardware PWM changes, and latches tach errors.

## Dependencies
The driver depends on platform/OF binding, Analog Devices AXI version macros, MMIO, clocks, interrupts, hwmon, and device property parsing for `pulses-per-revolution`.

## Integration Points
It registers `axi_fan_control` as a hwmon device and exposes standard fan/pwm/temp channels plus auto-point sysfs attributes. The interrupt path integrates with hwmon notifications and the core's autonomous temperature/PWM behavior.

## Risks
The code trusts `PWM_PERIOD` to be nonzero. PPR accepts only 1, 2, or 4. IRQ state has no explicit locking, so concurrent sysfs reads and IRQ updates rely on simple scalar access. Hardware/driver disagreement on HDL version aborts probe.

The local source shows an extra `{` at the start of `axi_fan_control_fan_is_visible()`, which is a build-risk signal in this snapshot.

## Test/Build Signals
Build should cover OF match data, ADI AXI common macros, hwmon info plus groups, and threaded IRQ registration. Runtime tests should validate version mismatch failure, missing/invalid PPR failure, PWM write/read round trips, fan fault clear-on-read, threshold conversions, and IRQ-driven `hwmon_notify_event()` behavior.

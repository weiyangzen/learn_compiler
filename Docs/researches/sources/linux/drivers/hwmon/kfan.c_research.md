# Research: sources/linux/drivers/hwmon/kfan.c

## Purpose
`kfan.c` is an auxiliary-bus hwmon driver for a KEBA fan controller FPGA IP core. It exposes fan fault/input and PWM input/control depending on hardware status bits.

## Important APIs and Data Structures
- Register constants cover control, status, and tachometer registers.
- Status bits report fan presence, regulable PWM support, tachometer support, and blocked state.
- `struct kfan` stores the MMIO base, detected tachometer/regulable booleans, and dynamically built hwmon channel/chip structures.
- Conversion helper `kfan_count_to_rpm()` maps tachometer counts to RPM using a fixed divider of 2.
- `kfan_hwmon_ops` implements `.read`, `.write`, and `.is_visible`.

## Control Flow
Probe locates the enclosing `keba_fan_auxdev`, maps its I/O resource, reads the status register to set `regulable` and `tacho`, builds `hwmon_fan` config with fault and optional input, builds a `hwmon_pwm` config, attaches both to `struct hwmon_chip_info`, and registers hwmon `kfan`.

Read callbacks return fault state, tachometer-derived RPM, or current PWM control value. Fault is true if the fan is not present or, for non-tachometer devices, the blocked bit is set. PWM writes accept 0..255; non-regulable hardware coerces any nonzero value to full on (`0xff`).

## Dependencies
- Auxiliary bus and `struct keba_fan_auxdev` from `linux/misc/keba.h`.
- MMIO byte/word accessors.
- hwmon `with_info` API with dynamically assembled channel info.

## Integration Points
- Auxiliary ID is `keba.fan`; driver/hwmon name is `kfan`.
- Parent KEBA device owns enumeration and I/O resource definition.
- Sysfs exposes `fan1_fault`, optional `fan1_input`, and writable `pwm1`.

## Risks
- `kfan_is_visible()` returns `fan_input` visible unconditionally at the operation layer, but the channel config omits input if no tachometer was detected; visibility ultimately depends on hwmon channel config.
- Tachometer count zero and `0xffff` both map to 0 RPM, which may hide distinct hardware states.
- Non-regulable PWM writes coerce nonzero requests to full speed rather than returning an error.
- Fault semantics differ depending on tachometer support.

## Test and Build Signals
- Build requires auxiliary bus, KEBA misc headers, hwmon, and IO APIs.
- Runtime tests should cover hardware with and without tachometer/regulation bits, PWM range validation, non-regulable coercion, missing fan fault, blocked fault, and RPM conversion.

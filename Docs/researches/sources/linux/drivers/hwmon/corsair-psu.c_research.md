# Research: sources/linux/drivers/hwmon/corsair-psu.c

## Purpose
This HID hwmon driver supports Corsair HXi/RMi-style power supplies with a vendor HID sensor protocol. It exposes PSU temperatures, fan speed, PWM mode/input, voltage rails, current rails, power readings, and selected critical thresholds.

## Important APIs and Data Structures
`struct corsairpsu_data` stores the HID device, hwmon/debugfs handles, response completion, command buffer, vendor/product strings, cached critical thresholds, support bitmasks, and command-support flags. Protocol constants define rail selection, sensor commands, init command, uptime/debugfs commands, rail counts, and labels.

Important helpers include `corsairpsu_usb_cmd()`, `corsairpsu_init()`, `corsairpsu_fwinfo()`, `corsairpsu_request()`, `corsairpsu_get_value()`, `corsairpsu_get_criticals()`, `corsairpsu_check_cmd_support()`, and the hwmon read/visibility/string callbacks.

## Control Flow
Probe allocates state and a 64-byte command buffer, starts and opens HID with hidraw, initializes completion, starts I/O, sends the special init command, reads vendor/product strings, probes critical threshold support, probes input-current command support, registers the `corsairpsu` hwmon device, and creates debugfs files.

`corsairpsu_usb_cmd()` sends a length/command/parameter report, waits up to 250 ms for a raw event, verifies the reply echoes the request, and optionally copies reply data. Rail-specific requests first select a rail. `corsairpsu_get_value()` converts little-endian reply bytes and LINEAR11 values to hwmon units. Debugfs reads uptime, total uptime, vendor, product, and OCP mode through the same protocol.

## Dependencies
The driver depends on HID, hwmon, debugfs, completions, jiffies, and the Corsair USB id table. It uses `late_initcall()` for built-in HID ordering and optional PM resume/reset_resume hooks to reinitialize the PSU microcontroller.

## Integration Points
Hwmon integration covers chip registration, two temperatures, fan, PWM, total and rail power, input and rail voltages, and input and rail currents. Visibility hides unsupported critical thresholds and unsupported input-current readings. Debugfs exposes non-hwmon telemetry and identity strings.

## Risks
The command buffer is reused for outgoing and incoming data without a separate mutex, so concurrent hwmon/debugfs reads could overlap unless serialized externally by call paths. Unsupported commands are detected by echoed command mismatch. Some PSU classes do not implement all commands, and OCP mode readings can be transient or bogus during rail-mode changes.

The local source has duplicated `PSU_CMD_IN_VOLTS` case and a duplicated `static const struct hwmon_ops corsairpsu_hwmon_ops = {` line, the latter being a build-risk signal.

## Test/Build Signals
Build should cover HID, PM guards, debugfs guards, and hwmon channel declarations. Runtime tests should validate init after resume, rail-selection sequencing, LINEAR11 conversion, support-bit visibility, unsupported command handling, debugfs uptime formatting, and clean cleanup on probe failures.

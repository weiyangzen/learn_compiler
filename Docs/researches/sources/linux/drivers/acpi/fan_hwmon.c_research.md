# Research: sources/linux/drivers/acpi/fan_hwmon.c

## Purpose
This file exposes ACPI fan telemetry through the Linux hwmon subsystem. It turns `_FST` and `_FPS` data into standard `fan` and `power` sensor channels.

## Important APIs/Data Structures
- `acpi_fan_get_current_fps()` maps the current `_FST.control` value to the corresponding `_FPS` entry.
- `acpi_fan_hwmon_is_visible()` decides which hwmon attributes exist for a given fan configuration.
- `acpi_fan_hwmon_read()` serves `fan_input`, `fan_target`, and `power_input`.
- `devm_acpi_fan_create_hwmon()` registers the hwmon device, while `acpi_fan_notify_hwmon()` emits change notifications.

## Control Flow
- Probe in `fan_core.c` calls `devm_acpi_fan_create_hwmon()` for `_FST`-capable fans.
- Visibility logic hides target speed and power when the fan is not ACPI 4, when fine-grained control has no exact `_FPS` mapping, or when all `_FPS` entries lack valid power.
- Reads always start by evaluating `_FST`; depending on the requested channel they either use `fst.speed` directly or match `fst.control` back to an `_FPS` state.
- ACPI notify handling in `fan_core.c` calls `acpi_fan_notify_hwmon()` so userland pollers can refresh cached readings.

## Dependencies
- Hwmon core APIs and channel descriptors.
- `fan.h` validators and `acpi_fan_get_fst()` from `fan_core.c`.
- ACPI fan private state stored on the device.

## Integration Points
- The hwmon device is named `acpi_fan` and is attached to the same Linux device managed by the fan core.
- Notification coupling with `fan_core.c` ensures user-visible events on fan-speed changes.

## Risks
- Current target/power lookup fails if `_FST.control` does not match any `_FPS` entry, producing `-EIO`.
- Firmware values may overflow `long` or use invalid sentinels; the code explicitly guards against both.
- Fine-grained control fans expose less hwmon surface because `_FPS` entries do not cover every possible control level.

## Test/Build Signals
- This file is only active when `CONFIG_HWMON` is reachable; otherwise `fan.h` provides stubs.
- Runtime evidence is creation of standard hwmon fan/power attributes and notification-driven updates after ACPI state changes.

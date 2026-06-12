# Research: sources/linux/drivers/acpi/fan_core.c

## Purpose
This is the main ACPI fan driver. It interprets firmware methods such as `_FST`, `_FIF`, `_FPS`, and `_FSL`, integrates the device with the thermal cooling framework, optionally exposes Microsoft fan `_DSM` extensions, and coordinates sysfs and hwmon support.

## Important APIs/Data Structures
- `fan_get_max_state()`, `fan_get_cur_state()`, and `fan_set_cur_state()` implement `thermal_cooling_device_ops`.
- `acpi_fan_get_fst()` is the core parser for `_FST` runtime status and is exported to sibling files.
- `_FIF` parsing happens in `acpi_fan_get_fif()`, `_FPS` parsing and sorting in `acpi_fan_get_fps()`.
- Microsoft extension handling uses `acpi_fan_dsm_init()`, `acpi_fan_dsm_start()`, and `acpi_fan_dsm_update_trips_points()`.
- Notification handling is centralized in `acpi_fan_notify_handler()`.
- `struct acpi_fan` from `fan.h` is the main per-device state.

## Control Flow
- `acpi_fan_probe()` allocates `struct acpi_fan`, detects whether `_FST` exists and whether full ACPI 4 control is available (`_FIF`, `_FPS`, `_FSL`), then parses those methods as needed.
- If `_FST` exists, probe initializes Microsoft `_DSM` support, hwmon, ACPI notify handling, optional initial trip-point programming, and sysfs attributes.
- The driver then registers a thermal cooling device. For ACPI 4 fans, state space comes from `_FPS` or fine-grained steps; legacy fans map state to ACPI power states.
- Runtime notifications with event `0x80` force `_FST` refresh, optionally update `_DSM` trip points, notify hwmon, and emit a userspace ACPI netlink event.
- Suspend/resume re-establishes the Microsoft extension state and refreshes power state for legacy fans.

## Dependencies
- ACPI method evaluation and `_DSM` support.
- Thermal cooling framework, platform driver core, and sysfs.
- `fan_attr.c` for extra sysfs files and `fan_hwmon.c` for hwmon exposure.
- `event.c` through `acpi_bus_generate_netlink_event()`.

## Integration Points
- The thermal subsystem consumes the registered cooling device and its state transitions.
- Hwmon integration is optional but probe-time coupled for `_FST`-capable devices.
- ACPI notify registration binds firmware event `0x80` to fan-state refresh.
- Microsoft-specific `_DSM` support extends standard ACPI behavior when firmware advertises the GUID and functions.

## Risks
- The driver trusts firmware package structure for `_FST`, `_FIF`, and `_FPS`; malformed objects return protocol or I/O errors and can abort probe.
- Fine-grained control and `_FPS` control-value matching can diverge if firmware reports inconsistent `_FST.control` values.
- `_DSM` trip-point logic is heuristic and depends on Windows-oriented firmware behavior; broken implementations may spam notifications or fail to refresh `_FST`.
- Probe has a long dependency chain; failures in hwmon, notify setup, or sysfs attribute creation abort otherwise usable fan support.

## Test/Build Signals
- ACPI match coverage comes from the ID table built around `ACPI_FAN_DEVICE_IDS`.
- Successful probe should create a thermal cooling device and, for `_FST` fans, sysfs attributes plus optional hwmon nodes.
- Runtime validation includes correct response to `0x80` ACPI notifications and successful `_FSL` state changes.
- PM hooks provide suspend/resume coverage signals for both legacy and ACPI 4 fan modes.

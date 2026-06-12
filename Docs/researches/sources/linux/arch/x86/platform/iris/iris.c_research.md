# Research: sources/linux/arch/x86/platform/iris/iris.c

## Purpose
This file installs a custom `pm_power_off` handler for Eurobraille Iris machines, which shut down through a special two-byte I/O pulse instead of APM or ACPI.

## Important APIs/Data Structures
- `iris_power_off()` emits the required hardware pulse sequence.
- `iris_probe()` validates the platform by reading a status port and, on success, replaces `pm_power_off`.
- `iris_driver` and a matching synthetic `iris` platform device tie the logic into the platform bus.
- `force` module parameter is mandatory to activate the driver.

## Control Flow
- `iris_init()` refuses to proceed unless `force=1` was supplied, then registers the platform driver and a simple platform device exposing the I/O range.
- Probe reads the input port; `0xff` is treated as “probably not Iris” and aborts installation.
- On success the old poweroff callback is saved and replaced.
- Remove/exit restore the previous callback and unregister the device/driver.

## Dependencies
- Uses direct x86 I/O port access and the platform bus.
- Depends on global `pm_power_off`.

## Integration Points
- Hooks into the system shutdown path by replacing `pm_power_off`.

## Risks
- Forcing the driver on non-Iris hardware can install an invalid shutdown sequence.
- Detection is weak by design because the platform lacks DMI support.
- The handler is global and can conflict conceptually with other platform poweroff providers.

## Test/Build Signals
- Built with `CONFIG_X86_32_IRIS`.
- Runtime logs explicitly state whether the force parameter was set, whether the machine appears to be Iris, and whether the handler was installed.

# Research: sources/linux/drivers/acpi/wakeup.c

## Purpose
This file manages ACPI wake-capable devices across suspend and resume. It enables or disables wake GPEs and wake power for devices already tracked on the global ACPI wakeup list, and it provides a small callback registry for drivers that share the SCI interrupt and need to report whether they caused a wake event.

## Important APIs/Data Structures
- `struct acpi_wakeup_handler` stores a linked-list node, a `bool (*wakeup)(void *context)` callback, and opaque context.
- `acpi_enable_wakeup_devices(u8 sleep_state)` enables wake masks and device wake power where appropriate.
- `acpi_disable_wakeup_devices(u8 sleep_state)` reverses that setup during resume or teardown.
- `acpi_wakeup_device_init()` enables button GPEs and marks wakeup-capable devices as enabled at init time.
- `acpi_register_wakeup_handler()` and `acpi_unregister_wakeup_handler()` maintain the SCI-sharing callback list.
- `acpi_check_wakeup_handlers()` runs the callbacks and returns true on the first positive wake claim.

## Control Flow
Wake device enable/disable walks `acpi_wakeup_device_list` and filters each device on three conditions: valid wake data, compatible target sleep state, and either `device_may_wakeup()` or nonzero `prepare_count`. Enabling first powers devices that userspace marked wake-capable, then sets the wake mask bit in the associated GPE. Disabling clears the wake mask and may power the device back down.

The handler registry is separate. Drivers call `acpi_register_wakeup_handler()` only if their wake IRQ equals the SCI IRQ. Registered handlers are stored under `acpi_wakeup_handler_mutex`. During resume-time wake attribution, `acpi_check_wakeup_handlers()` scans the list without locking because the comment states nothing else is running then.

## Dependencies
- ACPI wake list state and GPE helpers from other ACPI core files.
- Generic device wakeup APIs such as `device_may_wakeup()` and `device_can_wakeup()`.
- Global ACPI SCI IRQ state from sleep/interrupt handling code.

## Integration Points
- ACPI sleep entry/exit paths call the enable and disable helpers around system sleep state transitions.
- Individual drivers sharing the SCI can integrate through the exported handler registration APIs.
- Button devices get always-enabled GPE behavior via `acpi_wakeup_device_init()`.

## Risks
- The file intentionally avoids `acpi_device_lock` in suspend/resume paths; safety depends on the assumption that no hotplug occurs in S-state transitions.
- `acpi_check_wakeup_handlers()` is lockless and relies on execution context for safety.
- Wake behavior depends on `prepare_count` as well as `device_may_wakeup()`, so misuse elsewhere can keep wake masks active unexpectedly.

## Test/Build Signals
- Exports `acpi_register_wakeup_handler` and `acpi_unregister_wakeup_handler`, indicating external driver use is expected.
- Runtime validation is behavioral: suspend with known wake sources, confirm GPE wake masks toggle correctly, and verify shared-SCI devices can positively identify wake causes.

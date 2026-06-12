# Research: sources/linux/drivers/acpi/tiny-power-button.c

## Purpose
Implements a minimal ACPI power-button driver whose only job is to deliver a configurable signal to PID 1 when the ACPI power button fires. It avoids the full input/event-stack behavior of the regular button driver.

## Important APIs/data structures
- Module parameter `power_signal`, defaulting to `CONFIG_ACPI_TINY_POWER_BUTTON_SIGNAL`.
- ACPI match table covering `ACPI_BUTTON_HID_POWER` and `ACPI_BUTTON_HID_POWERF`.
- Notification/event handlers:
  - `acpi_tiny_power_button_notify()`
  - `acpi_tiny_power_button_notify_run()`
  - `acpi_tiny_power_button_event()`
- Driver hooks:
  - `acpi_tiny_power_button_probe()`
  - `acpi_tiny_power_button_remove()`

## Control flow
- Probe:
  - resolves the ACPI companion from the platform device.
  - if the ACPI device type is the fixed-feature power button, installs a fixed-event handler for `ACPI_EVENT_POWER_BUTTON`.
  - otherwise installs a standard ACPI device notify handler.
- Event delivery:
  - fixed-event callback `acpi_tiny_power_button_event()` defers work via `acpi_os_execute()` to avoid signaling in interrupt context.
  - deferred or direct notify path calls `kill_cad_pid(power_signal, 1)`, signaling init.
- Remove:
  - unregisters whichever handler type was installed and waits for async events to drain.

## Dependencies
- ACPI fixed-event and notify-handler APIs.
- Platform-device/ACPI companion model.
- `kill_cad_pid()` from the Linux signal/reboot path.
- Button HID constants from `<acpi/button.h>`.

## Integration points
- Intended for systems/userspace setups that want a direct init signal rather than richer button handling.
- Depends on ACPI fixed-power-button devices fabricated by scan code on platforms that lack FADT fixed-button flags.

## Risks
- Behavior is intentionally minimal; there is no input device, debounce logic, or policy layer here.
- Sending signals to PID 1 assumes init is prepared to handle the configured signal appropriately.
- The driver ignores the event code content and treats any notify as a power-button action.

## Test/build signals
- Build signal: module platform driver `acpi-tiny-power-button`.
- Runtime signals:
  - probe fails if ACPI companion or handler installation is unavailable.
  - async fixed-event path relies on `acpi_os_wait_events_complete()` during removal to avoid use-after-free.

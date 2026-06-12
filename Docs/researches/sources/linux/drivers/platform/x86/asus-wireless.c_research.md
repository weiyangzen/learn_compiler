# Research: sources/linux/drivers/platform/x86/asus-wireless.c

## Purpose

`asus-wireless.c` implements the ASUS ACPI wireless radio control driver for ACPI IDs `ATK4001` and `ATK4002`. It exposes a `KEY_RFKILL` input event for firmware notifications and, when the ACPI ID has known HSWC parameters, exposes an LED class device representing airplane/rfkill state.

## Important APIs and Data Structures

- `struct hswc_params` stores the firmware-specific values used with the ACPI `HSWC` method for radio on, off, and status queries.
- `struct asus_wireless_data` stores the input device, ACPI companion, selected HSWC parameter set, LED workqueue, LED work item, LED class device, and pending LED state.
- `device_ids` maps `ATK4001` and `ATK4002` to their corresponding HSWC command encodings.
- `asus_wireless_method()` is the shared ACPI helper that evaluates `HSWC` with one integer argument and optionally returns an integer result.
- `asus_wireless_notify()` handles ACPI device notifications and reports `KEY_RFKILL` on event `0x88`.

## Control Flow

Probe allocates `asus_wireless_data`, registers an input device named `"Asus Wireless Radio Control"`, and looks up the matching ACPI ID. If there is no recognized ACPI match, the input device remains registered and probe returns success without LED or notify setup.

For recognized IDs, probe stores the HSWC parameters, creates a single-thread workqueue, initializes LED work, configures an LED named `asus-wireless::airplane`, registers it with the LED core, then installs an ACPI device notify handler.

LED `brightness_get` synchronously calls `HSWC(status)` and reports full brightness only when firmware returns the ID-specific `on` value. LED `brightness_set` converts `LED_OFF` or nonzero brightness to the ID-specific `off` or `on` command and queues `led_state_update()` so ACPI evaluation happens in process context.

The notify handler accepts only event `0x88`; it emits a press/release pair for `KEY_RFKILL` through the input device. Unknown events are logged as notices.

Remove unregisters the ACPI notify handler and, if the workqueue was created, unregisters the LED class device and destroys the workqueue.

## Dependencies

The driver depends on ACPI companion devices, platform devices, the input subsystem, LED class device APIs, PCI vendor IDs for the input device identity, and a private ASUS ACPI `HSWC` method with model-specific parameter encodings.

## Integration Points

- Platform matching is through ACPI IDs `ATK4001` and `ATK4002`.
- Input integration is via `KEY_RFKILL`, allowing userspace rfkill hotkey handlers to react to firmware events.
- LED integration is via `asus-wireless::airplane` with default trigger `rfkill-none`.
- ACPI notification integration uses `acpi_dev_install_notify_handler()` with `ACPI_DEVICE_NOTIFY`.

## Risks

- The same input device is registered before ACPI ID-specific setup; unsupported IDs in the table behavior path may expose input without LED or notify support.
- `led_state_update()` ignores the ACPI return status, so write failures are visible only through ACPI debug/error logging.
- Notify handling is strict: only event `0x88` generates input. Firmware variants using other event codes will be ignored.
- Remove calls `acpi_dev_remove_notify_handler()` unconditionally even when probe returned before installing a handler; this relies on the ACPI helper tolerating absent handlers.
- LED workqueue lifetime is manual rather than devm-managed, so error and remove paths must stay paired.

## Test and Build Signals

- Build coverage needs ACPI, input, LED, platform device, and workqueue support.
- Runtime validation should exercise both `ATK4001` and `ATK4002` parameter sets if hardware is available, including `brightness_get`, `brightness_set`, suspend/resume LED flags, and ACPI event `0x88`.
- Useful logs include `Failed to eval method HSWC`, unknown ASHS event notices, LED registration errors, and notify-handler installation errors.

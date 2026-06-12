# Research: sources/linux/drivers/platform/chrome/cros_usbpd_notify.c

## Purpose
This driver is the notification fanout for Chrome EC USB Power Delivery events. It receives either ACPI notifications or Chrome EC MKBP host events, queries PD host-event status from the EC when possible, and calls a blocking notifier chain for downstream USB-PD consumers.

## Important APIs/Data Structures
The public API is `cros_usbpd_register_notify` and `cros_usbpd_unregister_notify`, exported GPL symbols wrapping a static blocking notifier chain. `struct cros_usbpd_notify_data` stores the device, EC pointer, and EC-event notifier block for platform mode.

## Control Flow
`cros_usbpd_get_event_and_notify` optionally sends `EC_CMD_PD_HOST_EVENT_STATUS` and forwards the returned status value to the notifier chain. ACPI mode binds to `GOOG0003`, installs an ACPI notify handler, and calls the helper on every ACPI notification. Platform mode binds to `cros-usbpd-notify`, registers with the parent EC event notifier, filters host events for `EC_HOST_EVENT_PD_MCU` or `EC_HOST_EVENT_USB_MUX`, then calls the same helper.

Module init registers the platform driver and, when ACPI is enabled, the ACPI-specific driver. Exit unregisters them in reverse order.

## Dependencies
The file depends on Chrome EC protocol/event APIs, ACPI notify APIs, platform devices, firmware node parent lookup, and Linux blocking notifier chains.

## Integration Points
Other kernel modules subscribe with `cros_usbpd_register_notify`. On newer ACPI hierarchies, the driver expects `GOOG0003` under Chrome EC `GOOG0004` and defers probing if that parent exists but the EC pointer is not ready.

## Risks
If the EC pointer is unavailable, the driver intentionally sends event value 0 for older device hierarchies. ACPI notifications are not filtered by event code before querying EC status. Platform notification depends on `cros_ec_get_host_event` and can ignore events without the PD or USB mux bits. Blocking notifier callbacks run in the caller's notification context and must avoid deadlocks.

## Test/Build Signals
Build with and without ACPI. Test notifier registration/unregistration, ACPI handler installation/removal, probe deferral under `GOOG0004`, MKBP host event filtering, EC status command failure fallback, and downstream callbacks receiving nonzero event masks.

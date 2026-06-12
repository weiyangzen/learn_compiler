# Research: sources/linux/drivers/platform/x86/uniwill/uniwill-wmi.c

## Purpose
Implements the Uniwill WMI event transport and notifier fanout used by the main Uniwill ACPI driver. It avoids WMI autoloading and is registered manually after DMI validation.

## Important APIs/Data Structures
Defines `UNIWILL_EVENT_GUID`, a `BLOCKING_NOTIFIER_HEAD`, `devm_uniwill_wmi_register_notifier()`, a WMI notify callback, a WMI device ID table, and a `wmi_driver` with `min_event_size = sizeof(u32)`.

## Control Flow
Consumers register a notifier block through the devm helper. When the WMI driver receives an event, `uniwill_wmi_notify()` accepts only integer ACPI objects, logs the value, and calls the blocking notifier chain with the event code. Module-level registration functions are called from `uniwill-acpi.c` init and exit.

## Dependencies
Depends on ACPI object typing, WMI driver APIs, Linux notifier chains, device-managed cleanup, and event constants declared in `uniwill-wmi.h`.

## Integration Points
`uniwill-acpi.c` registers the WMI driver only after a matching DMI system is found, then registers its own notifier to convert events into battery updates, sysfs notifications, USB-C priority restoration, or input events.

## Risks
The GUID is explicitly not fully trustworthy because it was copied from an example, so manual DMI-gated registration is required. Non-integer events are ignored. A blocking notifier means callbacks must not perform inappropriate long-running or reentrant work.

## Test/Build Signals
Build linkage with `uniwill-acpi.o` verifies exported declarations. Runtime signals include WMI driver registration after DMI match, debug logs for event values, and downstream hotkey/input behavior.

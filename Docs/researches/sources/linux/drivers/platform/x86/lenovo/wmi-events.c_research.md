# Research: sources/linux/drivers/platform/x86/lenovo/wmi-events.c

## Purpose
This file implements a shared Lenovo WMI event fan-out driver. It receives hardware WMI events, validates them, and dispatches supported events through a blocking notifier chain.

## Important APIs/Data Structures
`struct lwmi_events_priv` stores the matched WMI device and event type. The exported APIs are `lwmi_events_register_notifier()`, `lwmi_events_unregister_notifier()`, and `devm_lwmi_events_register_notifier()` in namespace `LENOVO_WMI_EVENTS`. The current event GUID maps to `LWMI_EVENT_THERMAL_MODE`.

## Control Flow
Probe stores the event type supplied by the WMI ID table. `lwmi_events_notify()` accepts integer thermal-mode events, validates the value against known GameZone thermal modes, then calls `blocking_notifier_call_chain()` with the selected mode. Bad types, invalid modes, and unsupported event types are ignored or logged.

## Dependencies
The driver depends on WMI notify delivery, ACPI object types, blocking notifier chains, and thermal-mode constants from `wmi-helpers.h`.

## Integration Points
`wmi-gamezone.c` registers a notifier to update platform profile state when thermal-mode events arrive. Other Lenovo drivers can use the exported notifier helpers. The WMI ID table binds GUID `D320289E-8FEA-41E0-86F9-911D83151B5F`.

## Risks
Only one event type is implemented, so future GUIDs need explicit validation branches. Invalid mode values are rejected, which protects consumers but may hide firmware changes until the enum is updated. Notifier failures are reported only when the call chain returns `NOTIFY_BAD`.

## Test/Build Signals
Build signals include exported namespace use and WMI module registration. Runtime tests should inject or observe integer events for quiet, balanced, performance, extreme, and custom modes and verify consumers receive exactly those validated modes.

# Research: sources/linux/drivers/greybus/interface.c

## Purpose

This file implements Greybus interface devices: physical module links that can be powered, activated, routed, enabled, populated from manifests, runtime suspended, mode-switched, and removed.

## Important APIs/Data Structures

- `gb_interface_create()`, `gb_interface_add()`, `gb_interface_del()`, and `gb_interface_put()` manage device lifetime.
- `gb_interface_activate()` and `gb_interface_deactivate()` control VSYS, REFCLK, UniPro, SVC activation, DME reads, route creation, and hibernate teardown.
- `gb_interface_enable()` and `gb_interface_disable()` create/destroy the control device and bundles.
- `gb_interface_request_mode_switch()` and `gb_interface_mailbox_event()` coordinate firmware mode switches.
- Sysfs attributes expose DDBL1 IDs, Greybus vendor/product/serial, interface ID/type, power state, and SVC power monitor samples.

## Control Flow

Creation initializes lists, mutex, mode-switch work, completion, invalid device ID, device metadata, and runtime-PM autosuspend delay. Activation powers the interface in order, asks the SVC to activate it, reads DME/GMP attributes, allocates an SVC device ID, creates a route to the AP, marks it active, and traces success. Error paths hibernate and power down in reverse order.

Enable first reads and clears init status, creates and enables the control connection, fetches manifest size and contents, parses bundles with `gb_manifest_parse()`, gets bundle versions, registers the control device, enables interface runtime PM, and registers each bundle. Disable resumes the interface, optionally marks forced disconnect, destroys bundles, prepares control deactivation when appropriate, removes/disables/releases control, and disables runtime PM.

Runtime suspend prepares and suspends control, hibernates the link, delays for standby, and disables REFCLK. Runtime resume re-enables REFCLK, asks SVC to resume the interface, and resumes control.

## Dependencies

The file depends on SVC operations for power, DME, route, resume, and pwrmon sampling; control-device helpers for manifest and control connection operations; bundle helpers for child devices; manifest parsing; runtime PM; workqueues; completions; and Greybus tracepoints.

## Integration Points

`module.c` creates, activates, adds, enables, disables, deactivates, deletes, and puts interfaces during hotplug. `svc.c` delivers mailbox and oops events into this file. Protocol drivers bind to bundles created during interface enable. Userspace can influence power through sysfs `power_state`.

## Risks

The interface mutex is required for activation, enable, disable, deactivation, and mode-switch state; missing it risks races with hotplug or mailbox events. Mode-switch work intentionally disables the interface while holding extra control/interface references. Hardware quirks for ES2/ES3 change init-status handling, CPort features, forced disable, bundle activation, and PM behavior. Route/device-ID cleanup must match successful allocation or device IDs leak from the SVC map.

## Test/Build Signals

Build signals include all SVC, control, bundle, manifest, and PM helper references resolving. Runtime signals include sysfs interface attributes, activation traces, control and bundle registration, successful manifest fetch/parse, route creation, mode-switch completion or timeout logs, and clean disable/deactivate traces during module removal.

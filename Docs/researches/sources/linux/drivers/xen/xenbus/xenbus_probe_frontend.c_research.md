# Research: sources/linux/drivers/xen/xenbus/xenbus_probe_frontend.c

## Purpose
`xenbus_probe_frontend.c` implements the Xen PV frontend bus. It enumerates frontend device nodes under `device`, registers frontend drivers, handles backend state watches, coordinates shutdown and suspend/resume, waits for boot-critical devices to connect, and resets stale frontend/backend states after kexec/kdump on HVM.

## Important APIs and Data Structures
- `xenbus_frontend` is the `struct xen_bus_type` for root `device`, path depth 2, and Linux bus name `xen`.
- `frontend_bus_id()` maps `device/<type>/<id>` to `<type>-<id>`.
- `xenbus_probe_frontend()` creates frontend devices, skipping `console/0`.
- `xenbus_pm_ops` wires freeze/thaw/restore to Xenbus helpers.
- `fe_watch` watches the `device` root for hotplug changes.
- `__xenbus_register_frontend()` registers frontend drivers and optionally waits for matching devices.
- Boot wait helpers scan connecting devices and print status on timeout.

## Control Flow
At subsys init, the frontend bus registers and installs a Xenstore notifier. Once Xenstore is ready, `frontend_probe_and_watch()` resets stale HVM frontend states if needed, probes existing frontend devices, and registers the root watch. Device changes under `device` flow through `xenbus_dev_changed()`. Probe wraps generic `xenbus_dev_probe()` and initializes delayed restore work when Xenstore is local.

Otherend state changes use generic `xenbus_otherend_changed()` with shutdown-closing handling enabled. Shutdown moves connected frontends to `Closing` and waits up to five seconds for `dev->down`. Boot waiting runs at late init for PV devices, first allowing 30 seconds for nonessential devices and then up to 270 seconds for essential devices, printing unconnected status.

The reset path walks all `device/<class>/<dev>` nodes, finds frontends in `Connected` or `Closed`, reads backend state, watches backend state, and drives frontend state through `Closing`, `Closed`, and `Initialising` until the backend reaches `InitWait`.

## Dependencies
The file depends on Xenbus generic probe/client helpers, Xenstore directory and read/write APIs, Linux bus/PM/shutdown infrastructure, wait queues and timeouts, Xen HVM/domain helpers, and platform PCI callback readiness through the core Xenbus init path.

## Integration Points
Frontend drivers register through `xenbus_register_frontend()`, which resolves to `__xenbus_register_frontend()`. Uevents advertise `MODALIAS=xen:<type>`. Generic probe code reads backend details via `read_backend_details()`. Boot wait coordinates with frontend driver optional `is_ready()` and `not_essential` flags.

## Risks
Boot waiting can delay boot for minutes if frontend devices or backends do not connect. Resetting HVM frontend state manipulates Xenstore states directly and relies on backend watches/timeouts. `console/0` is ignored as a special-case legacy entry. Local Xenstore restore defers work asynchronously, so drivers must handle delayed rewatch/reprobe behavior.

## Test and Build Signals
Build requires `CONFIG_XEN_XENBUS_FRONTEND`. Runtime signals include bus `xen` registration, frontend uevents with `xen:<type>` modaliases, frontend devices under sysfs with Xenbus attributes, successful backend state watch callbacks, shutdown completion or timeout messages, boot wait progress messages, and reconnect logs from `xenbus_reset_state()` on HVM kexec/kdump paths.

# Research: sources/linux/drivers/xen/xenbus/xenbus_probe_backend.c

## Purpose
`xenbus_probe_backend.c` implements the Xenbus backend bus. It enumerates backend Xenstore paths, creates Linux devices for backend instances, formats backend bus IDs and uevents, registers backend drivers, watches backend node changes, reports online state, and provides a memory-pressure callback path for backend drivers.

## Important APIs and Data Structures
- `xenbus_backend` is the `struct xen_bus_type` for root `backend`, path depth 3, and Linux bus name `xen-backend`.
- `backend_bus_id()` maps `backend/<type>/<frontend>/<id>` into bus IDs like `<type>-<frontend-domid>-<id>`.
- `xenbus_probe_backend()` and `xenbus_probe_backend_unit()` enumerate backend units.
- `be_watch` watches the `backend` root and calls `xenbus_dev_changed()`.
- `read_frontend_details()` reads `frontend-id` and `frontend`.
- `xenbus_dev_is_online()` reads the backend node `online` flag.
- `__xenbus_register_backend()` registers backend drivers against this bus.

## Control Flow
At subsys init, the backend bus is registered and a Xenstore notifier is installed. Once Xenstore is ready, `backend_probe_and_watch()` probes all existing backend devices and registers the root watch. Enumeration walks `backend/<type>/<domid>/<unit>` and calls generic `xenbus_probe_node()` for each unit. When Xenstore changes under `backend`, `backend_changed()` calls `xenbus_dev_changed()` to add or remove devices.

Driver registration sets `read_otherend_details` to `read_frontend_details()` and delegates to `xenbus_register_driver_common()`. Backend device probing/removal is otherwise handled by generic code in `xenbus_probe.c`. A shrinker calls each backend driver's optional `reclaim_memory()` method under `reclaim_sem` during memory pressure.

## Dependencies
The file depends on backend Xenbus configuration, Linux bus and shrinker APIs, Xenstore directory/read helpers, kernel uevents, and generic Xenbus functions from `xenbus.h`.

## Integration Points
Backend drivers such as xen-pciback and xen-scsiback register through `xenbus_register_backend()`, which resolves here. Uevents advertise `MODALIAS=xen-backend:<type>` and Xenbus path details for module loading and hotplug tooling. Generic probe code uses this bus's `otherend_changed` wrapper to call backend driver state handlers.

## Risks
`backend_bus_id()` depends on valid `frontend-id` and `frontend` nodes and returns errors if the frontend path is empty or missing. The watch coalescing function `frontend_will_handle()` only queues a new otherend event when no pending event exists, so drivers must tolerate collapsed transitions. Shrinker allocation failure only logs a warning and disables reclaim callbacks.

## Test and Build Signals
Build requires `CONFIG_XEN_BACKEND`. Runtime signals include registration of bus `xen-backend`, uevents with `xen-backend` modaliases, successful probing of nested backend paths, backend drivers receiving frontend state changes, `online` flag behavior for closed devices, and memory-pressure callbacks when drivers implement `reclaim_memory`.

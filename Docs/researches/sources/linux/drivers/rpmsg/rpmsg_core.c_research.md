# Research: sources/linux/drivers/rpmsg/rpmsg_core.c

## Purpose
This file implements the generic rpmsg bus and public rpmsg helper APIs. It provides the `rpmsg` class, bus matching, device registration, endpoint lifecycle wrappers, send wrappers, flow-control helpers, sysfs attributes, and driver registration plumbing.

## Important APIs and data structures
Exports include `rpmsg_class`, `rpmsg_create_channel()`, `rpmsg_release_channel()`, `rpmsg_create_ept()`, `rpmsg_destroy_ept()`, `rpmsg_send()`, `rpmsg_sendto()`, `rpmsg_trysend()`, `rpmsg_trysendto()`, `rpmsg_poll()`, `rpmsg_set_flow_control()`, `rpmsg_get_mtu()`, `rpmsg_find_device()`, `rpmsg_register_device_override()`, `rpmsg_register_device()`, `rpmsg_unregister_device()`, `__register_rpmsg_driver()`, and `unregister_rpmsg_driver()`. It operates on public `struct rpmsg_device`, `struct rpmsg_driver`, and internal ops tables from `rpmsg_internal.h`.

## Control flow
Core init registers the class and bus. Device matching prefers `driver_override`, then rpmsg ID table names, then OF matching. Probe attaches a PM domain, creates the default endpoint when the driver supplies a callback, calls the driver's probe method, and optionally announces channel creation. Remove announces destroy, calls driver remove, and destroys the default endpoint. Registering a device initializes its `struct device`, assigns the rpmsg bus, optional override, and adds it to the driver model.

## Dependencies
The core depends on Linux driver model, OF modalias helpers, PM domains, module infrastructure, and the endpoint/device operation contracts declared in `rpmsg_internal.h`.

## Integration points
All rpmsg transports register devices through this file. Transport-specific behavior is supplied by `rpdev->ops` and `ept->ops`. Client drivers register through `register_rpmsg_driver()`, match service names, and use exported send/endpoint helpers. Sysfs exposes name, source, destination, announce state, modalias, and driver override.

## Risks
The public wrappers return `-ENXIO`, `-EOPNOTSUPP`, or NULL when a transport does not implement an operation, so client drivers must handle optional capabilities. Probe error unwinding must avoid leaking default endpoints or power-domain attachments. `driver_override_store()` changes matching behavior and must be synchronized by the driver core.

## Test and build signals
Build signals are successful `postcore_initcall` registration and symbol resolution for transports. Runtime signals include `/sys/bus/rpmsg`, `/sys/class/rpmsg`, correct modalias uevents, successful binding by service name, endpoint creation on driver probe, and clean device unregister.

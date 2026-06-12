# Research: sources/linux/drivers/greybus/svc.c

## Purpose

This file implements the Greybus SVC device and protocol handling. It manages SVC handshake state, interface power/control operations, routing and connection commands, power-monitor access, module hotplug events, mailbox/oops events, watchdog sysfs controls, and SVC debugfs.

## Important APIs/Data Structures

- `struct gb_svc_deferred_request` carries incoming SVC events into the ordered SVC workqueue.
- `gb_svc_create()`, `gb_svc_add()`, `gb_svc_del()`, and `gb_svc_put()` manage the SVC device and static connection.
- Exported/control helpers include interface power toggles, activation/resume, DME peer get/set, connection create/destroy, route create/destroy, power-mode programming, ping, and pwrmon interface sampling.
- `gb_svc_request_handler()` enforces protocol-version and hello ordering before accepting other SVC requests.
- Sysfs attributes expose `endo_id`, `ap_intf_id`, `intf_eject`, `watchdog`, and `watchdog_action`.

## Control Flow

`gb_svc_create()` allocates an ordered workqueue, initializes the device, initializes the SVC device-ID map, creates a static SVC connection on `GB_SVC_CPORT_ID`, and stores the SVC as connection data. `gb_svc_add()` enables that connection.

Incoming SVC requests are serialized by the connection handling path. `gb_svc_request_handler()` requires protocol version first, SVC hello second, and other events only after hello. Version requests negotiate supported protocol numbers and allocate a response. Hello records endo/AP interface IDs, registers the SVC device, creates the watchdog, queues a deferred AP-link power-mode change, and initializes debugfs.

Hotplug and asynchronous events are validated for payload length, then queued to `svc->wq`. Deferred handlers create/delete modules, mark modules disconnected, disable/deactivate oops interfaces, and dispatch mailbox events to `gb_interface_mailbox_event()`.

Deletion disables SVC RX, removes debugfs/watchdog/device if registered, flushes deferred work, removes all modules, and disables the SVC connection.

## Dependencies

This file depends on Greybus operation helpers, connection helpers, module/interface lifecycle functions, SVC watchdog functions, debugfs, workqueues, IDA, sysfs, and endian helpers. It relies on SVC protocol structs and constants from `<linux/greybus.h>`.

## Integration Points

`hd.c` creates the SVC for every host device. `interface.c` calls SVC helpers for power, DME, activation, routes, resume, and power monitoring. `module.c` uses `gb_svc_intf_eject()`. The watchdog in `svc_watchdog.c` pings through `gb_svc_ping()`. Userspace observes and controls watchdog/ejection through SVC sysfs and pwrmon through debugfs.

## Risks

The SVC state machine rejects out-of-order requests; transport or firmware bugs during startup prevent device registration. Deferred hotplug work intentionally outlives the request handler, so operation references must be balanced. Module list lookups assume stable ordered SVC work and host module list manipulation. Forced eject is explicitly a hack and may bypass graceful cleanup. Debugfs pwrmon setup tolerates missing or invalid rail data by removing partial entries.

## Test/Build Signals

Build signals include SVC protocol structs, watchdog helpers, and module/interface symbols resolving. Runtime signals include successful protocol-version/hello exchange, SVC device registration with correct `endo_id` and `ap_intf_id`, module inserted/removed processing, mailbox-triggered mode switches, debugfs pwrmon files, watchdog sysfs behavior, and clean `gb_svc_del()` flushing without deferred-work leaks.

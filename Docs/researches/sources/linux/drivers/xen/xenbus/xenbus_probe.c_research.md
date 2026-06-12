# Research: sources/linux/drivers/xen/xenbus/xenbus_probe.c

## Purpose
`xenbus_probe.c` is the generic Xenbus core. It initializes access to Xenstore for PV, HVM, and local xenstored configurations; registers notifier infrastructure; creates generic Xenbus devices from Xenstore nodes; binds drivers; manages otherend watches; handles suspend/resume; and exposes common device sysfs attributes.

## Important APIs and Data Structures
- Globals `xen_store_evtchn`, `xen_store_interface`, `xen_store_domain_type`, and `xenstored_ready` describe Xenstore transport state.
- `xenbus_match()`, `xenbus_dev_probe()`, `xenbus_dev_remove()`, `xenbus_register_driver_common()`, and `xenbus_unregister_driver()` implement generic Linux driver-model integration.
- `xenbus_probe_node()`, `xenbus_probe_devices()`, and `xenbus_dev_changed()` enumerate and react to Xenstore device nodes.
- `xenbus_read_otherend_details()` and `xenbus_otherend_changed()` manage peer path/id and state callbacks.
- `xenbus_dev_freeze()`, `xenbus_dev_restore()`, and `xenbus_dev_thaw()` support PM/suspend.
- Notifier APIs `register_xenstore_notifier()` and `unregister_xenstore_notifier()` announce Xenstore readiness.

## Control Flow
`xenbus_init()` runs at postcore init, determines Xenstore mode, initializes ring ops, obtains or creates the Xenstore page and event channel, maps the interface, optionally binds a late-init IRQ for not-yet-ready HVM Xenstore, calls `xs_init()` when appropriate, registers resume notification, and creates a compatibility xenfs mountpoint when configured. `xenbus_probe_initcall()` later calls `xenbus_probe()` immediately when Xenstore is ready or starts `xenbus_probe_thread()` to wait on `xb_waitq`.

When Xenstore is ready, `xenbus_probe()` marks readiness, maps the interface if needed, frees late-init IRQ, initializes HVM Xenstore comms if deferred, and notifies registered frontend/backend bus code. Device probing allocates `struct xenbus_device` from a Xenstore node in `Initialising` state, registers it with the Linux bus, reads peer details, calls the driver probe, registers an otherend state watch, and creates sysfs statistics. Node-change handling either removes vanished devices or probes new ones, including special frontend reconnection behavior when backend state resets.

## Dependencies
The file depends on Xen domain/HVM/PV helpers, HVM params, Xen event channels, memory mapping, Xenstore APIs, Linux driver core, notifiers, kthreads, procfs compatibility, and internal Xenbus comms/ring helpers.

## Integration Points
Frontend and backend probe files register notifiers that run once Xenstore is ready. Client helpers rely on globals initialized here. Device drivers register through `xenbus_register_driver_common()` via frontend/backend wrappers. Low-level comms use `xen_store_interface` and `xen_store_evtchn`.

## Risks
Initialization differs significantly across PV, HVM, and local xenstored paths. HVM may defer until callback interrupts and Xenstore page are ready. `xenbus_dev_changed()` must avoid stale device objects when backend domains crash and tools reset state. Otherend watches are freed/recreated across restore. Device removal may force state to `Closed` for drivers that do not allow rebind.

## Test and Build Signals
Signals include successful postcore Xenbus init, correct `xen_store_domain_type`, mapped Xenstore interface with `XENSTORE_CONNECTED`, `xs_init()` success, registered Xenstore notifiers, sysfs attributes `nodename`, `devtype`, `modalias`, `state`, Xenbus statistics group, frontend/backend bus enumeration after readiness, and correct resume update of `xen_store_evtchn`.

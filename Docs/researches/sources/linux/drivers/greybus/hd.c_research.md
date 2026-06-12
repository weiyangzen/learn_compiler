# Research: sources/linux/drivers/greybus/hd.c

## Purpose

This file implements Greybus host-device objects. A host device represents a transport instance, owns CPort allocation state, creates the SVC device, and exposes a stable bridge between transport callbacks and the Greybus core.

## Important APIs/Data Structures

- `gb_hd_create()` allocates and initializes `struct gb_host_device` plus driver-private storage.
- `gb_hd_add()`, `gb_hd_del()`, `gb_hd_shutdown()`, and `gb_hd_put()` manage host-device lifetime.
- `gb_hd_output()` calls an optional transport output callback for control/vendor requests.
- `gb_hd_cport_reserve()`, `gb_hd_cport_release_reserved()`, `gb_hd_cport_allocate()`, and `gb_hd_cport_release()` manage AP-side CPort IDs.
- `greybus_hd_type` defines the host-device release callback.
- `gb_hd_bus_id_map` allocates visible Greybus bus IDs.

## Control Flow

`gb_hd_create()` validates mandatory transport callbacks, message buffer size, and CPort count, clamps the buffer size to the Greybus protocol maximum, allocates a bus ID, initializes lists and ID maps, sets up the device under the Greybus bus, and creates the SVC object with `gb_svc_create()`.

`gb_hd_add()` registers the host device and enables the SVC connection through `gb_svc_add()`. If SVC add fails, the host device is removed again. `gb_hd_del()` traces removal, tears down the SVC first so hotplug work is flushed before interfaces disappear, then removes the host device. Final release drops the SVC reference, frees the bus ID, destroys the CPort map, and frees memory.

CPort allocation normally uses the host IDA, but transports can override allocation and release through their `gb_hd_driver` callbacks.

## Dependencies

This file depends on Linux device core, IDA allocation, slab allocation, Greybus SVC APIs, and tracepoints. It relies on transport-provided `struct gb_hd_driver` callbacks for message send/cancel and optional CPort/output behavior.

## Integration Points

Transport drivers such as ES2 USB and BeaglePlay HDLC call `gb_hd_create()` and `gb_hd_add()` during probe, then `gb_hd_del()` and `gb_hd_put()` during disconnect. Connection and operation code later calls transport callbacks through `hd->driver`. SVC is always created as part of host construction.

## Risks

Transport callback validation only checks mandatory send/cancel callbacks; optional callbacks must be guarded by callers. Host private data is embedded after the host structure, so transports must cast consistently. Teardown order matters: removing the SVC after interfaces could leave deferred hotplug work racing with destroyed devices. CPort allocation callers are responsible for serialization.

## Test/Build Signals

Build signals include exported host-device symbols resolving for transports and tracepoint exports compiling. Runtime signals include `greybusN` devices with `bus_id`, successful SVC connection enabling, valid CPort allocation ranges, and clean `gb_hd_del()`/release trace events during transport removal.

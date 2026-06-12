# Research: sources/linux/include/xen/xenbus.h

## Purpose
`xenbus.h` declares Linux's XenBus driver framework and XenStore access API used by Xen frontend/backend devices to discover peers, exchange configuration, watch state changes, allocate rings, and manage event channels.

## Important APIs/data structures
- `struct xenbus_watch` stores watched path, pending count, optional `will_handle`, and process-context callback.
- `struct xenbus_device` represents a XenBus device, peer path/id, state, watch, Linux device, completion/work, reclaim semaphore, and event statistics.
- `struct xenbus_driver` provides probe, remove, suspend/resume, peer-state, readiness, uevent, and memory reclaim callbacks.
- `struct xenbus_transaction`, `XBT_NIL`, and APIs such as `xenbus_read`, `write`, `directory`, `rm`, `transaction_start/end`, `scanf`, `printf`, and `gather`.
- Ring/event helpers include `xenbus_setup_ring`, `map_ring_valloc`, `alloc_evtchn`, and teardown/free counterparts.

## Control flow
Drivers register as frontends or backends, probe matching XenStore device nodes, read/write configuration under transactions, register watches for peer state, switch their XenBus state, allocate shared rings and event channels, and tear everything down on remove or suspend.

## Dependencies
The header depends on Linux driver core, work/completion/semaphore APIs, Xen public grant-table, XenBus state, XenStore wire protocol, and event-channel interfaces.

## Integration points
It is the primary integration layer for Xen block, net, console, SCSI, and other PV devices. It also exposes `xen_xenbus_fops`, `xen_store_interface`, and `xen_store_evtchn` for device-node and store plumbing.

## Risks
Watch callbacks can race with device removal, so `vanished`, pending counts, and teardown order matter. Empty XenStore reads are normalized by `XENBUS_IS_ERR_READ`. Ring grant counts are bounded by `XENBUS_MAX_RING_GRANTS`.

## Test/build signals
Build signals come from all XenBus drivers. Runtime signals include registered devices, watch callbacks firing, state transitions to `Connected`, successful ring/event-channel setup, and useful `xenbus_dev_error/fatal` diagnostics.

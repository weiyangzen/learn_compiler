# Research: sources/linux/drivers/s390/scsi/zfcp_ccw.c

## Purpose
This file registers zfcp with the S/390 common I/O CCW layer and implements probe, remove, online, offline, notify, and shutdown callbacks for FCP devices. It also provides reference-safe lookup and put helpers for adapters associated with CCW devices.

## Important APIs/Data Structures
- `zfcp_ccw_driver` is the exported `struct ccw_driver` for zfcp.
- `zfcp_ccw_device_id[]` matches supported FCP device/model combinations.
- `zfcp_ccw_adapter_by_cdev()` gets the adapter from a CCW device and increments its kref.
- `zfcp_ccw_adapter_put()` drops the adapter reference under the same lock.
- `zfcp_ccw_activate()` starts adapter recovery and waits for port scanning.

## Control Flow
Probe is intentionally lightweight and defers allocation until the first online request. Set-online obtains or creates an adapter, resets request counters, activates the adapter through ERP reopen, forces a port scan, and drops the adapter reference. Set-offline marks the adapter not running, requests adapter shutdown through ERP, waits for ERP completion, and drops the reference. Remove first sets the CCW device offline, detaches all units and ports from adapter lists under locks, unregisters their devices, and unregisters the adapter. Notify maps CIO events to adapter shutdown or reopen actions. Shutdown requests adapter shutdown, waits for ERP, kills the ERP thread, and releases the adapter.

## Dependencies
The file depends on Linux module support, S/390 CCW/common I/O APIs, zfcp external declarations, ERP helpers, FC port scanning, request-list checks, and adapter lifecycle helpers implemented elsewhere in the zfcp driver.

## Integration Points
`zfcp_ccw_driver` is registered by `zfcp_aux.c` during module init. The driver callbacks are invoked by the common I/O layer for matching FCP devices. Adapter reference helpers are used by auxiliary setup and teardown paths. Notify and shutdown connect hardware/path events to zfcp recovery and SCSI visibility.

## Risks
Adapter lifetime depends on consistent use of `zfcp_ccw_adapter_ref_lock` and krefs. Remove detaches unit and port lists before unregistering devices; races with work items or ERP can cause stale references if ordering changes. Online must reject inconsistent request-list state. CIO event handling must distinguish gone/no-path/boxed shutdown cases from operational reopen cases. Probe deferral means later online failures are user-visible.

## Test/Build Signals
Build signals include successful registration of the CCW driver and device ID table. Runtime checks include CCW online creating or reusing adapters, offline shutting down cleanly, remove unregistering all child units and ports, CIO notify events producing expected recovery/shutdown behavior, and shutdown waiting for ERP completion before thread kill.

# Research: sources/linux/include/xen/interface/io/xenbus.h

## Purpose
`io/xenbus.h` defines the shared XenBus device-state enumeration used by Xen frontend and backend drivers. It provides the small public ABI vocabulary for device initialization, connection, reconfiguration, and teardown.

## Important APIs/data structures
- `enum xenbus_state` is the central data structure.
- States include `XenbusStateInitialising`, `InitWait`, `Initialised`, `Connected`, `Closing`, `Closed`, `Reconfiguring`, and `Reconfigured`.
- `XenbusStateUnknown` is the default or unreadable state value.

## Control flow
Drivers publish their current state into XenStore and watch the peer state. A normal setup moves from `Initialising` through wait/initialized states to `Connected`. Removal and error paths move through `Closing` to `Closed`. Dynamic device changes can use `Reconfiguring` and `Reconfigured` before returning to `Connected`.

## Dependencies
This header has no include dependencies beyond C enum support. Its values are consumed by Linux `xenbus.h`, XenStore device trees, frontend/backend drivers, and userspace toolstacks that observe or write XenStore state nodes.

## Integration points
It is included by higher-level XenBus Linux headers and by individual Xen I/O protocol headers that document state transitions. The values are serialized as integers in XenStore `state` nodes.

## Risks
The enum values are ABI-stable. Renumbering or reinterpreting states can break old drivers or toolstacks. The states only describe XenBus protocol progress, not readiness of the Linux block, net, SCSI, or other device subsystems.

## Test/build signals
Compilation verifies enum availability for Xen drivers. Runtime evidence is visible in XenStore state nodes and driver logs showing peer transitions, especially successful movement to `XenbusStateConnected` and clean teardown to `Closed`.

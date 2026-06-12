# Research: sources/linux/include/linux/greybus/svc.h

## Purpose
This header defines the Greybus SVC object and APIs for switch/controller management of interfaces, routes, CPorts, power modes, watchdogs, and power monitoring.

## Important APIs/Data Structures
`struct gb_svc` embeds a device, host-device pointer, control connection, state machine enum, device ID allocator, workqueue, endo/AP interface IDs, protocol version, watchdog pointer/action, debugfs entry, and power-monitor rail data. SVC flags describe CPort flow-control capabilities. APIs cover route and connection create/destroy, interface power rails and UniPro state, DME peer access, power-mode setup, ping, watchdog management, and power-monitor samples.

## Control Flow
The host creates/adds an SVC, negotiates protocol state through reset/version/hello, assigns interface device IDs, creates routes and CPort connections, manages interface activation/resume/eject, and tears down routes on disconnect.

## Dependencies
The header depends on device model types, ID allocation, workqueues, debugfs objects, Greybus host/connection structures, and SVC protocol payloads.

## Integration Points
Host devices point to their SVC. Interface and connection lifecycle code calls SVC APIs to make hardware routes and power states match Greybus core objects.

## Risks
SVC is the control plane for transport topology; failed route or CPort operations can leave software and hardware state divergent. Watchdog action can reset UniPro or panic the kernel, so configuration must be deliberate.

## Test/Build Signals
Build signals include Greybus SVC implementation. Runtime signals include successful version/hello negotiation, route creation/destruction, interface power transitions, DME reads/writes, watchdog toggling, and power-monitor debugfs sampling.

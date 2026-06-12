# Research: sources/linux/drivers/scsi/csiostor/csio_rnode.h

## Purpose
`csio_rnode.h` defines the remote FCoE node interface for csiostor. It describes rnode state-machine events, role flags, statistics, transport-visible attributes, and the public APIs used by local-node, SCSI, and FC transport code to look up, confirm, register, unregister, and close remote ports.

## Important APIs/Data Structures
`enum csio_rn_ev` names state-machine events such as logged-in, PRLI done, PLOGI/PRLI/LOGO/PRLO received, down, close, and name missing. `struct csio_rnode_stats` counts errors, firmware events, state-machine events, and reset statistics. Role flags identify initiator, target, fabric, name-server, and NPort roles.

`struct csio_rnode` stores the state machine, owning lnode, firmware flow ID, pending host completion queue, NPort ID, FCP flags, current/previous firmware events, role, firmware rdev entry, service parameters, FC transport rport, supported classes, max frame size, SCSI ID, and stats.

## Control Flow
The header has no direct execution. In `csio_rnode.c`, firmware RDEV events are translated to `enum csio_rn_ev`, then posted to the state machine embedded as the first member of `struct csio_rnode`. Lookup APIs find nodes by NPort ID, WWPN, or firmware flow ID; confirmation APIs update or allocate nodes before state transitions.

## Dependencies
It depends on `csio_defs.h` for shared state-machine and firmware event constants. Consumers also need lnode definitions and FC transport types, which are included by implementation files rather than this compact header.

## Integration Points
`csio_lnode.c` owns the per-lnode rnode list and dispatches firmware remote-device events to the APIs declared here. SCSI paths attach I/O to rnodes and use role/transport state to decide target availability. FC transport integration uses `csio_reg_rnode()` and `csio_unreg_rnode()` to expose or remove remote ports.

## Risks
The state machine must remain the first member because list/state helpers cast list nodes through `struct csio_sm`. The `rdev_entry` pointer references firmware event payload data and must only be used while valid in the event flow. Role flags affect SCSI target discovery and target counts. The `host_cmpl_q` must be empty by rnode exit or explicitly cleaned during unregister.

## Test/Build Signals
Build should catch prototype drift with `csio_rnode.c` and transport implementations. Runtime signals include correct rnode state strings, successful lookup by NPort ID, remote ports registering only after validated login/PRLI events, devloss closing stale nodes, and reset counters updating through SCSI error-handling paths.

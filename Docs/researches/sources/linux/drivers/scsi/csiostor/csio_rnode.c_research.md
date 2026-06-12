# Research: sources/linux/drivers/scsi/csiostor/csio_rnode.c

## Purpose
`csio_rnode.c` implements remote FCoE node tracking and state transitions. It maps firmware remote-device events to driver rnode events, allocates and matches rnodes by flow ID/WWPN/port ID, validates firmware remote-port parameters, registers/unregisters FC remote ports with the transport layer, handles device-loss cleanup, and frees rnodes when they return to uninitialized state.

## Important APIs/Data Structures
Public entry points implemented in this file are `csio_is_rnode_ready()`, `csio_rnode_lookup_portid()`, `csio_confirm_rnode()`, `csio_rnode_fwevt_handler()`, `csio_put_rnode()`, and `csio_rnode_devloss_handler()`. The file also calls transport registration hooks `csio_reg_rnode()` and `csio_unreg_rnode()` declared in the rnode header.

Core state lives in `struct csio_rnode`, including firmware flow ID, FC NPort ID, service parameters, role flags, transport `fc_rport`, pending host completion queue, and state-machine stats. Local state functions are `csio_rns_uninit`, `csio_rns_ready`, `csio_rns_offline`, and `csio_rns_disappeared`.

## Control Flow
Firmware RDEV event causes are translated through `fwevt_to_rnevt`. `csio_confirm_rnode()` first drops fabric-controller ports, then tries to find an existing rnode by flow ID, duplicate flow ID across other lnodes, WWPN, or well-known NPort ID. It updates the selected rnode's flow ID and firmware rdev entry or allocates a new rnode from the hardware mempool.

The rnode state machine moves uninit/offline/disappeared nodes to ready on login/PLOGI after parameter verification, registers transport rports, and starts FDMI when the management server appears. Ready nodes update registration on PRLI, move offline on down/logo, move disappeared on name-missing, and close to uninit on reset/remove. Unregistration drains host completion queues and calls SCSI cleanup outside transport unregister.

## Dependencies
The file depends on Linux string helpers, SCSI device and FC transport APIs, FC ELS/FS constants, and local hardware, lnode, and rnode contracts. It relies on the lnode hardware lock around state-machine operations and on mempools allocated by `csio_init.c`.

## Integration Points
`csio_lnode.c` calls `csio_confirm_rnode()` and `csio_rnode_fwevt_handler()` when firmware RDEV WRs arrive. Transport registration functions `csio_reg_rnode()` and `csio_unreg_rnode()` are external hooks used by this file to expose or remove FC remote ports. SCSI error and device-loss paths use rnode state and `host_cmpl_q` to complete or clean pending I/O.

## Risks
Rnode matching is complex because firmware flow IDs can change while WWPN or well-known NPort identity remains stable. Incorrect matching can duplicate remote ports or attach events to the wrong lnode. Parameter verification rejects invalid fabric/name-server IDs and zero WWNs for regular/name-server ports; bad firmware data drops events. Target counters and scan counters are decremented on unregister and must not underflow. `csio_put_rnode()` asserts the node is uninit, so callers must drive close/down state first.

## Test/Build Signals
Build should resolve FC role/type constants and transport registration declarations. Runtime signals include remote ports appearing after FLOGI/PLOGI/PRLI events, target counts increasing only for target-capable rnodes, FDMI starting when the management server rnode is ready, remote ports unregistering on link down/logo/name missing, device-loss handler freeing offline rnodes, and no duplicate rnodes after relogin or flow-ID changes.

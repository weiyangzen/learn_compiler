# Research: sources/linux/drivers/scsi/csiostor/csio_attr.c

## Purpose

`csio_attr.c` implements Fibre Channel transport-class integration for the Chelsio FCoE driver. It registers/unregisters remote ports, initializes and refreshes FC host attributes, reports FC statistics, handles dev-loss timeout callbacks, and implements NPIV virtual-port create/delete/disable operations.

## Important APIs and Data Structures

- `csio_reg_rnode()` and `csio_unreg_rnode()` connect driver remote-node state (`struct csio_rnode`) to FC transport `struct fc_rport` objects.
- `csio_lnode_async_event()` maps local-node FC events to transport-side updates, especially FC attribute refresh and NPIV vport state changes.
- `csio_fchost_attr_init()` seeds `fc_host_*` attributes from a `struct csio_lnode`.
- Host-attribute callbacks include `csio_get_host_port_id()`, `csio_get_host_port_type()`, `csio_get_host_port_state()`, `csio_get_host_speed()`, `csio_get_host_fabric_name()`, and `csio_get_stats()`.
- NPIV helpers include `csio_vport_create()`, `csio_vport_delete()`, `csio_vport_disable()`, `csio_fcoe_alloc_vnp()`, and `csio_fcoe_free_vnp()`.
- `csio_fc_transport_funcs` is the physical-port `struct fc_function_template`; `csio_fc_transport_vport_funcs` is the virtual-port template.

## Control Flow

Remote-port registration builds `fc_rport_identifiers` from rnode WWNN, WWPN, NPort ID, and role. If the rnode already has an initiator/target role, it updates the existing rport role; otherwise it calls `fc_remote_port_add()`, stores the driver rnode pointer in rport private data under the SCSI host lock, sets max frame size and supported class, updates roles with `fc_remote_port_rolechg()`, and caches the SCSI target ID.

Host attribute callbacks read local-node and hardware state under `hw->lock` and populate FC transport cached attributes. Port state is derived from local-node state strings, port speed from `hw->pport[ln->portid].link_speed`, and fabric name from the FLOGI rnode if present. Statistics combine firmware FCoE port stats from `csio_get_phy_port_stats()` with local-node counters and reset timing.

Vport creation starts from a physical lnode's `Scsi_Host`, creates a child lnode with `csio_shost_init()`, validates optional WWNN/WWPN values, rejects duplicate WWPNs, sets the FC vport to initializing, allocates a firmware VNP through a mailbox command, stores the lnode in `fc_vport->dd_data`, backfills generated names, and initializes FC host attributes. Delete and disable paths block SCSI requests, clean up I/O for the lnode, stop or close the local node, free the VNP when applicable, update FC vport state, and release the SCSI host.

Dev-loss timeout callback recovers the rnode from `rport->dd_data`, ignores removal or already-ready rnodes, increments stats, queues a `CSIO_EVT_DEV_LOSS` event, and schedules the hardware event worker if no firmware event is pending.

## Dependencies

- FC transport class APIs: `fc_remote_port_add()`, `fc_remote_port_delete()`, `fc_remote_port_rolechg()`, `fc_vport_set_state()`, `fc_function_template`, and `fc_host_*` macros.
- Driver-local lnode/rnode/hardware APIs from `csio_init.h` and related headers supply WWN conversion, state checks, mailbox builders, mailbox issue, SCSI cleanup, and event queueing.
- Firmware mailbox command structures for FCoE VNP allocation/free and port statistics.
- SCSI request blocking/unblocking protects vport teardown and disable transitions.

## Integration Points

- The FC transport templates are registered by the driver initialization path outside this file and determine which sysfs attributes and operations the SCSI/FC transport exposes.
- `csio_reg_rnode()` and `csio_unreg_rnode()` are called by remote-node discovery/loss code to synchronize driver state with the FC transport.
- NPIV operations are invoked by the FC transport when userspace creates, deletes, disables, or enables vports.
- Dev-loss events are serialized through the hardware event queue and eventually handled by rnode logic.

## Risks

- `csio_reg_rnode()` asserts `rport != NULL` when updating roles for an rnode that already has initiator/target role; unexpected role transitions can trigger a BUG.
- VNP mailbox commands are issued while holding `hw->lock`, with retry sleeps requiring lock release/reacquire; changes here can affect latency and lock ordering.
- Vport create failure must call `csio_shost_exit()` after partial lnode setup, while success transfers ownership to `fc_vport->dd_data`.
- Statistics accumulate by adding firmware counters into `ln->fch_stats` on each read, so repeated polling may produce cumulative behavior dependent on firmware counter semantics.
- Dev-loss callback queues a pointer to `rn`; correctness depends on rnode lifetime lasting until the event worker processes it.

## Test and Build Signals

- Build requires `SCSI_FC_ATTRS` and the csiostor internal headers/functions listed in the Makefile.
- Runtime signals include FC host sysfs attributes showing WWNN/WWPN, NPort ID, port type/state/speed, fabric name, FC4 support, rport attributes, and vport support.
- Functional tests should cover remote-port add/role-change/delete, vport create with generated and user-provided WWNs, duplicate/invalid WWN rejection, vport disable/enable/delete, dev-loss timeout, and stats reads.

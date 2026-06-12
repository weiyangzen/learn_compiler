# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_qp_grp.c

## Purpose
This file implements usNIC QP groups, the driver abstraction that maps one IB UD QP to VF hardware resources, forwarding filters, transport identity, sysfs/debugfs entries, and IOMMU PD attachment.

## Important APIs/Data Structures
Public APIs include state string/dump helpers, `usnic_ib_qp_grp_create`, `usnic_ib_qp_grp_destroy`, `usnic_ib_qp_grp_modify`, and `usnic_ib_qp_grp_get_chunk`. Core data is `struct usnic_ib_qp_grp`, `struct usnic_ib_qp_grp_flow`, VNIC resource chunks, `struct usnic_transport_spec`, and `min_transport_spec`.

## Control Flow
Create verifies the requested resource spec satisfies the selected transport, allocates WQ/RQ/CQ chunks from a VF, binds the VF to the PD/IOMMU domain, initializes QP group state, creates the initial flow, derives QP number from port/socket, and adds a sysfs QPN entry. Modify implements a state machine: RESET/INIT manage flows, RTR enables hardware QPs, RTS is currently a no-op after RTR, and ERR disables QPs, releases flows, and dispatches QP fatal events. Destroy requires RESET, removes flows/sysfs, unbinds VF/PD, and frees resources.

## Dependencies
It depends on VNIC resource APIs, forwarding APIs, UIOM attach/detach, debugfs, sysfs, transport helpers, RDMA QP states/events, spinlocks, and usNIC logging.

## Integration Points
`usnic_ib_verbs.c` calls create/modify/destroy while handling RDMA QP verbs. `usnic_ib_main.c` calls modify-to-error for disruptive netdev/IP events. `usnic_fwd.c` performs firmware filter and QP enable/disable commands requested here.

## Risks
This file is high risk because it couples resource ownership, flow lifetime, lock ordering, IOMMU attachment, and RDMA events. Incorrect transitions can leak filters, leave QPs enabled, double-detach PDs, or expose stale sysfs/debugfs entries. The QP number is transport-derived, so port/socket uniqueness matters.

## Test/Build Signals
Runtime signals include successful create/destroy of QP groups for both custom RoCE and UDP transports, correct sysfs/debugfs entries, no resource leaks after reset/error transitions, and QPs becoming unusable after PF link/MAC/IP disruptions.

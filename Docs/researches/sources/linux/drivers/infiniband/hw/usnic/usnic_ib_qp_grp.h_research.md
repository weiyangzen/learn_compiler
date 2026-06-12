# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_qp_grp.h

## Purpose
This header defines the usNIC QP group model and the public QP group management API.

## Important APIs/Data Structures
`struct usnic_ib_qp_grp` embeds `ib_qp`, state, group ID, forwarding device, user context, flow list, VNIC resource chunks, owner PID, VF link, lock, and sysfs kobject. `struct usnic_ib_qp_grp_flow` binds a forwarding flow to a transport-specific port or socket and debugfs metadata.

## Control Flow
The header itself has no runtime flow. It exposes creation, destruction, modification, dump, resource lookup, and `to_uqp_grp` conversion routines implemented in `usnic_ib_qp_grp.c`.

## Dependencies
It depends on debugfs, RDMA verbs, usNIC core types, ABI transport definitions, forwarding types, and VNIC resource types.

## Integration Points
The verbs layer embeds QP group objects through RDMA object-size setup and calls this API for QP lifecycle. Sysfs and debugfs use the structures for visibility. Forwarding code uses QP group flow data indirectly.

## Risks
The structure is shared by several subsystems, so field lifetime is important. `kobj`, `dbgfs_dentry`, flow list, and VF/resource pointers must be initialized and torn down in the right order.

## Test/Build Signals
Build signals include successful inclusion by verbs, sysfs, debugfs, and main code. Runtime signals are valid QP numbers, QP dump output, and clean flow/resource removal on destroy.

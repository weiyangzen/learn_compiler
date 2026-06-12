# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib.h

## Purpose
This header defines the core usNIC RDMA driver objects embedded in RDMA core objects and shared across the usNIC implementation.

## Important APIs/Data Structures
Key structures are `usnic_ib_ucontext`, `usnic_ib_pd`, `usnic_ib_cq`, `usnic_ib_mr`, `usnic_ib_dev`, and `usnic_ib_vf`. It also defines constants for one RDMA port and one completion vector, declares `usnic_ib_share_vf`, and provides `container_of` helpers such as `to_usdev`, `to_upd`, and `to_umr`.

## Control Flow
The header has no independent runtime flow. Its inline helpers are used throughout verbs, QP group, sysfs, and main driver paths to recover usNIC objects from RDMA core handles.

## Dependencies
It depends on Linux IOMMU/netdevice types, RDMA verbs types, usNIC ABI definitions, and VNIC resource declarations.

## Integration Points
`usnic_ib_main.c` allocates and registers `usnic_ib_dev` and owns `usnic_ib_vf` discovery. `usnic_ib_verbs.c` allocates contexts, PDs, CQs, MRs, and QPs using these embedded objects. `usnic_ib_qp_grp.c` binds QP groups to VFs and PDs.

## Risks
Locking expectations are encoded in comments and structure ownership: context QP lists are protected by `usdev_lock`, VFs have their own locks, and PDs hold UIOM domains. Container helper misuse would corrupt object interpretation.

## Test/Build Signals
Build signals include successful RDMA object-size initialization in the main device ops. Runtime signals include stable VF/context/QP list management during create/destroy and hotplug events.

# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_main.c

## Purpose
This file is the usNIC module and device-management core. It registers the PCI driver, creates PF-backed RDMA devices, tracks VFs, handles netdev/IP events, and wires usNIC verbs into RDMA core.

## Important APIs/Data Structures
Important objects include global module parameters `usnic_log_lvl` and `usnic_ib_share_vf`, the PF list protected by `usnic_ib_ibdev_list_lock`, `usnic_dev_ops`, PCI ID/driver tables, and notifier blocks. Static helpers manage PF discovery, PF removal, VF probe/remove, and QP error transitions.

## Control Flow
Module init registers the PCI driver, netdevice notifier, inet address notifier, transport subsystem, and debugfs. VF probe enforces IOMMU mapping, enables PCI, allocates VNIC state, discovers or creates the PF RDMA device, attaches the VF to the PF list, and records per-VF resource counts. PF add allocates an `ib_device`, creates forwarding state, registers device ops, registers with RDMA core, snapshots MAC/MTU/link/IP, derives node GUID, and initializes VF refs. Netdev/IP events update forwarding state, dispatch RDMA events, and move active QP groups to error on disruptive changes.

## Dependencies
It depends on Linux module, PCI, netdevice, inet notifier, RDMA user verbs/address helpers, usNIC ABI/common/forwarding/debugfs/transport/UIOM/sysfs/QP group modules, and VNIC resource management.

## Integration Points
This is the integration root for the usNIC driver. It binds `usnic_dev_ops` to RDMA core, calls sysfs/debugfs registration, delegates verbs to `usnic_ib_verbs.c`, QP group state to `usnic_ib_qp_grp.c`, and forwarding state to `usnic_fwd.c`.

## Risks
Hotplug and notifier ordering are sensitive. PF lifetime is tied to VF refcounting, netdev events can race with QP lifecycle, and the code depends on `usdev_lock` being held before walking context/QP lists. Runtime requires IOMMU; probe fails without it.

## Test/Build Signals
Build signals include successful module compilation and registration of `usnic_dev_ops`. Runtime signals include PCI probe/remove logs, RDMA device registration as `usnic_%d`, sysfs `qpn` directory creation, correct port/GID events on link/MAC/IP changes, and teardown without leaked VFs or PF devices.

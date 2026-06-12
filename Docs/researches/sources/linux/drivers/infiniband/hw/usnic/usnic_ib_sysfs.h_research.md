# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_sysfs.h

## Purpose
This header declares sysfs support for usNIC PF devices and QP groups.

## Important APIs/Data Structures
It exposes `usnic_ib_sysfs_register_usdev`, `usnic_ib_sysfs_unregister_usdev`, `usnic_ib_sysfs_qpn_add`, `usnic_ib_sysfs_qpn_remove`, and the external `usnic_attr_group`.

## Control Flow
The header has no executable flow. The declared functions are called during PF registration/removal and QP group create/destroy.

## Dependencies
It includes `usnic_ib.h` for `struct usnic_ib_dev`; QP group declarations are available through included core headers in implementation contexts.

## Integration Points
`usnic_ib_main.c` uses the device-level registration functions and assigns `usnic_attr_group` to RDMA device ops. `usnic_ib_qp_grp.c` uses the QPN functions for per-QP sysfs entries.

## Risks
The header is small but part of the sysfs/kobject lifetime contract. Prototype drift or missing `usnic_attr_group` export would break device registration builds.

## Test/Build Signals
Build signals are successful references from main and QP group code. Runtime signals are creation/removal of the `qpn` sysfs directory and individual QPN entries.

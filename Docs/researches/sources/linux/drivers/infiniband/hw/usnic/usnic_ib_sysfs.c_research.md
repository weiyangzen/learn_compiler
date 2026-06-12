# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_ib_sysfs.c

## Purpose
This file implements usNIC sysfs attributes for PF-level configuration and per-QPN visibility.

## Important APIs/Data Structures
It defines read-only device attributes `board_id`, `config`, `iface`, `max_vf`, `qp_per_vf`, and `cq_per_vf`, exported through `usnic_attr_group`. It also defines `struct qpn_attribute`, QPN kobject sysfs ops, QPN attributes `context` and `summary`, and APIs to register/unregister the PF `qpn` directory and add/remove QPN objects.

## Control Flow
PF attributes format data from `usnic_ib_dev`, often under `usdev_lock`. `usnic_ib_sysfs_register_usdev` creates a `qpn` kobject under the RDMA device kobject. QP group creation adds a child kobject named by group ID; removal drops both the QP kobject and the parent ref. QPN summary walks resource chunks and prints QPN, state, PID, VF index, and resource indices.

## Dependencies
It depends on RDMA device/sysfs integration, usNIC core objects, QP group structures, VNIC resource string helpers, verbs declarations, and logging.

## Integration Points
`usnic_ib_main.c` registers/unregisters PF sysfs support and attaches `usnic_attr_group` to device ops. `usnic_ib_qp_grp.c` adds/removes per-QPN entries during QP group lifecycle.

## Risks
Kobject reference balancing is critical. If QPN add partially fails, visibility is lost but QP creation continues. Summary reads assume QP group resources and VF remain valid while sysfs reads execute.

## Test/Build Signals
Runtime signals are device sysfs files under the RDMA device and a `qpn/<grp_id>/summary` entry for active QP groups. Build signals include matching `usnic_attr_group` declaration in the header and use in device ops.

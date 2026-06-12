# Research: sources/linux/drivers/infiniband/hw/mana/qp.c

## Purpose
This file implements MANA QP creation, modification, destruction, RSS steering setup, raw Ethernet QPs, RC QPs, kernel UD/GSI QPs, QP table management, and CQ list membership.

## Important APIs/data structures
- `mana_ib_create_qp()`, `mana_ib_modify_qp()`, and `mana_ib_destroy_qp()` are the RDMA core QP operations.
- Creation paths split into `mana_ib_create_qp_rss()`, `mana_ib_create_qp_raw()`, `mana_ib_create_rc_qp()`, and `mana_ib_create_ud_qp()`.
- QP table helpers insert/remove RC QPs by QPN and UD/GSI QPs by send/receive queue IDs.
- `mana_ib_cfg_vport_steering()` programs RSS indirection and hash key on the Ethernet vPort.

## Control flow
Raw-packet QPs either create RSS receive WQ objects for an indirection table or create one transmit WQ object and configure the vPort for the PD. RC QPs import user queue buffers, create an RNIC RC QP, return firmware queue IDs, and store the QP in the xarray. UD/GSI QPs are kernel-only: they allocate GDMA queues, create shadow queues, create an RNIC UD QP, store queue IDs, insert QP lookup entries, and add the QP to send/receive CQ lists. Modify QP sends a state command and, when AV attributes are present, encodes MAC/GID/UDP path data. Destruction reverses each creation path and disables RSS steering before destroying RSS WQs.

## Dependencies
The file depends on queue creation and RNIC command helpers from `main.c`, CQ callback helpers from `cq.c`, MANA Ethernet WQ object APIs, RDMA udata ABI structures, xarray QP lookup, netdevice/port context state, and shadow queues.

## Integration points
`device.c` installs QP ops. `cq.c` uses the QP xarray and CQ lists for completion processing. `wr.c` posts WQEs only for UD/GSI QPs created here. `main.c` supplies vPort and firmware helpers.

## Risks
Raw/RSS paths are tightly coupled to parent Ethernet vPort state and must transfer GDMA-region ownership exactly once. User-level UD QPs are unsupported. Cleanup has many partial-allocation paths; queue indexes skipped for RC FMR must not be destroyed as valid queues. `mana_ib_destroy_qp_rss()` disables RX steering best-effort because userspace owns the CQ polling path.

## Test/build signals
Build validates MANA ABI create-QP structures and queue type constants. Runtime signals include raw QP creation returning SQ/CQ IDs, RSS creation returning table entries, RC QP queue IDs returned to userspace, kernel GSI/UD QPs completing through shadow queues, and QP fatal events resolving through the xarray.

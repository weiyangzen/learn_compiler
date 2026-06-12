# Research: sources/linux/drivers/infiniband/hw/mana/cq.c

## Purpose
This file implements MANA completion queue lifecycle, notification, polling, CQ callback installation, and UD/GSI shadow completion processing.

## Important APIs/data structures
- `mana_ib_create_cq()` and `mana_ib_destroy_cq()` allocate queues, create/destroy RNIC CQs, and manage callback table entries.
- `mana_ib_install_cq_cb()` and `mana_ib_remove_cq_cb()` attach/remove GDMA CQ callbacks in `gc->cq_table`.
- `mana_ib_poll_cq()` polls GDMA CQEs, updates shadow queues, and returns RDMA work completions.
- `mana_ib_arm_cq()` arms kernel-backed CQs.
- `mana_drain_gsi_sqs()` marks pending GSI sends as failed during device removal.

## Control flow
CQ creation handles userspace queues by importing a user buffer and kernel queues by allocating a GDMA CQ. RNIC devices additionally send a create-CQ command and install a callback. Polling locks `cq_lock`, drains available GDMA completions via `mana_gd_poll_cq()`, maps each CQE to a QP from `qp_table_wq`, advances UD shadow queues, then converts completed shadow WQEs to `ib_wc` entries from send and receive QP lists. Destroy removes the callback, destroys the RNIC CQ, and destroys queue memory.

## Dependencies
The file depends on `mana_ib_queue` creation helpers from `main.c`, RNIC create/destroy helpers from `main.c`, shadow queue helpers, GDMA CQ polling/ringing, xarray QP lookup helpers from `mana_ib.h`, RDMA core CQ APIs, and MANA ABI create-CQ udata structures.

## Integration points
`device.c` installs create, destroy, poll, and notify functions in the RDMA ops table. `qp.c` registers QPs on CQ send/recv lists for shadow-completion harvesting. `wr.c` posts UD WQEs that later complete through this path.

## Risks
`mana_ib_arm_cq()` rejects user-backed CQs because `queue.kmem` is absent. Callback-table insertion assumes one CQ per GDMA CQ ID. Shadow completion handling only covers UD/GSI; other QP types rely on firmware/user handling or separate paths. Destroy calls callback removal even for non-RNIC or invalid IDs, so guards must remain correct.

## Test/build signals
Build requires CQ command structures, `COMP_ENTRY_SIZE`, and shadow queue types from `mana_ib.h`. Runtime signals include successful CQ ID returned to userspace, callbacks firing completion handlers, `poll_cq` returning UD send/recv completions, and no stale `gc->cq_table` entries after destroy.

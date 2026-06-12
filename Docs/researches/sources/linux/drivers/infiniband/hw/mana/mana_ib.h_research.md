# Research: sources/linux/drivers/infiniband/hw/mana/mana_ib.h

## Purpose
This header is the central contract for the MANA RDMA provider. It defines provider objects, firmware command payloads, hardware data formats, inline helpers, capability bits, constants, and function prototypes shared by all MANA implementation files.

## Important APIs/data structures
- Provider wrappers include `mana_ib_dev`, `mana_ib_queue`, `mana_ib_pd`, `mana_ib_cq`, `mana_ib_qp`, `mana_ib_wq`, `mana_ib_mr`, `mana_ib_mw`, `mana_ib_dm`, `mana_ib_ah`, and `mana_ib_ucontext`.
- Queue models include raw SQ, RC queue array, UD queue array, CQ lists, and UD/GSI shadow queues.
- Firmware command enums and structs cover adapter caps, RNIC adapter create/destroy, address configuration, CQ/QP create/destroy, QP state, CQEs, WQE OOB data, and counter queries.
- Inline helpers include `mdev_to_gc()`, `mana_get_qp_ref()`, `mana_put_qp_ref()`, `mana_ib_is_rnic()`, `mana_ib_get_netdev()`, and `copy_in_reverse()`.

## Control flow
The header has no standalone runtime flow, but its inline QP reference helpers lock the QP xarray, optionally tag send queue IDs with `MANA_SENDQ_MASK`, increment/decrement refcounts, and complete QP teardown when references drain.

## Dependencies
It includes RDMA verbs, MAD, umem iteration, uverbs ioctl, MANA ABI, DMA pool, and parent MANA network headers. It also includes `shadow_queue.h` and `counters.h`, forming the shared compile surface for the driver.

## Integration points
Every MANA source in this work item includes this header. `device.c` consumes prototypes to build operation tables; `main.c`, `cq.c`, `qp.c`, `mr.c`, `wq.c`, `wr.c`, `ah.c`, and `counters.c` share object layouts through it.

## Risks
Firmware command structures are marked hardware data and must remain layout-compatible with firmware. Header coupling is broad, and the include relationship with `counters.h` relies on include guards. Xarray QP lookup uses queue IDs and a send-mask bit, so queue ID ranges must not collide with `MANA_SENDQ_MASK`.

## Test/build signals
Successful compile and module load validate object layouts and prototypes at source level. Runtime validation includes correct capability reporting, QP lookup from CQEs, and firmware accepting command payload sizes and message versions.

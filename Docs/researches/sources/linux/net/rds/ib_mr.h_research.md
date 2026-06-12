# Research: sources/linux/net/rds/ib_mr.h

## Purpose
Declares RDS/IB memory-region pool constants, FRMR state, memory-region structures, pool structures, and MR management APIs shared by RDMA and FRMR implementation files.

## Important APIs/Data Structures
- `RDS_MR_1M_POOL_SIZE`, `RDS_MR_1M_MSG_SIZE`, `RDS_MR_8K_MSG_SIZE`, `RDS_MR_8K_SCALE`, and `RDS_MR_8K_POOL_SIZE` define pool sizing policy.
- `enum rds_ib_fr_state` distinguishes free, in-use, and stale fast-registration MRs.
- `struct rds_ib_frmr` stores the IB MR and registration/invalidation completion state.
- `struct rds_ib_mr` is the transport-private MR object stored behind RDS MR handles.
- `struct rds_ib_mr_pool` tracks free/drop/clean lists, flush worker, item/dirty counts, pinned-page limits, and pool geometry.
- Function prototypes cover pool creation/destruction, MR get/free/sync/flush, lkey lookup, teardown, reuse, FRMR registration, and unregistration.

## Control Flow
The header supports the MR lifecycle used by RDS RDMA operations: initialize MR subsystem, create per-device pools, allocate or reuse an MR, map/register it against a scatterlist, expose key/lkey to callers, sync DMA for CPU or device, free or invalidate it, periodically flush dirty pools, and destroy pools during device/module teardown.

## Dependencies
Depends on RDS core types, RDS/IB connection/device types, Linux kernel headers, scatterlists via included headers, workqueues, llist, atomics, and IB verbs through `ib.h`.

## Integration Points
Included by `ib.c`, `ib_cm.c`, `ib_frmr.c`, and RDMA implementation files. Its public functions are used through `rds_ib_transport` callbacks for `get_mr`, `sync_mr`, `free_mr`, and `flush_mrs`.

## Risks
Pool sizing constants directly affect memory pinning pressure and MR reuse behavior. The union in `struct rds_ib_mr` supports FRMR and plain MR/ODP style storage, so users must honor the selected path. Pool lists are lockless or separately locked, making ownership transitions important. Stale MRs must not return to clean reuse.

## Test/Build Signals
Build signals include successful inclusion across all RDS/IB files and matching prototypes. Runtime signals include MR subsystem init/exit, pool flush worker behavior, pool depletion counters, MR reuse versus allocation, correct lkey/key return, sync/free callbacks from RDS RDMA APIs, and pool destruction after all MRs are reclaimed.

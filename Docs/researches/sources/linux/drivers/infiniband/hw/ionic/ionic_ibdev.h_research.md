# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_ibdev.h

## Purpose
`ionic_ibdev.h` is the central private header for the Ionic RDMA driver. It defines driver-owned RDMA objects, queue/admin/event state, constants, object-cast helpers, and cross-file prototypes for admin, control path, datapath, stats, and page-table helpers.

## Important APIs/Data Structures
The main device object is `struct ionic_ibdev`, embedding `struct ib_device`, `struct ionic_lif_cfg`, resource allocators, QP/CQ xarrays, admin/EQ arrays, reset/admin work state, and stats buffers. Queue/event/admin structures include `struct ionic_eq`, `struct ionic_admin_wr`, `struct ionic_aq`, and `struct ionic_admin_wr_q`.

Verbs objects include `struct ionic_ctx`, `struct ionic_pd`, `struct ionic_vcq`, `struct ionic_cq`, `struct ionic_qp`, `struct ionic_ah`, `struct ionic_mr`, `struct ionic_counter_stats`, and `struct ionic_counter`. Important helpers include `to_ionic_ibdev()`, `to_ionic_ctx()`, `to_ionic_pd()`, `to_ionic_vcq()`, `to_ionic_vcq_cq()`, `to_ionic_qp()`, `ionic_ctx_dbid()`, `ionic_obj_dbid()`, `ionic_ibop_is_local()`, and kref completion callbacks.

## Control Flow
This header does not implement the driver flow by itself; it establishes the shared state used by that flow. `ionic_ibdev.c` allocates and registers `ionic_ibdev`. Control-path files create PD/AH/MR/CQ/QP objects and populate queues, CMB mappings, page-table buffers, and xarray entries. `ionic_datapath.c` consumes `ionic_qp`, `ionic_cq`, queue, and metadata fields for posting and polling. Admin files consume `ionic_aq` and `ionic_admin_wr`. Stats code consumes the counter structures.

## Dependencies
The header depends on RDMA core headers (`ib_verbs`, `ib_pack`, `iter`, `uverbs_ioctl`), Ionic userspace ABI (`rdma/ionic-abi.h`), net Ionic API/register headers, and local `ionic_fw.h`, `ionic_queue.h`, `ionic_res.h`, and `ionic_lif_cfg.h`.

## Integration Points
Every Ionic RDMA implementation file in this subset includes or relies on this header. The prototypes connect `ionic_ibdev.c` ops table to implementations in datapath, stats, page-table, admin, and control-path modules. The embedded RDMA core objects and `container_of()` helpers are the integration contract with RDMA core object allocation via `INIT_RDMA_OBJ_SIZE`.

## Risks
This file contains concurrency-critical fields, including QP/CQ spinlocks, krefs, completions, admin-state atomics, and flush lists. Object layout affects `container_of()` casts and RDMA core allocation sizes. Several resource IDs are firmware-visible and must remain consistent with `ionic_res.h` transforms and LIF capability counts. The header duplicates `IONIC_SPEC_HIGH`, and prototypes must stay synchronized with implementation signatures.

## Test/Build Signals
Build coverage is broad because most Ionic RDMA files include this header. Useful signals are clean compilation of all prototypes, successful object allocation through RDMA core, no kref completion leaks on QP/CQ destroy, correct mmap/user-context behavior, and stable xarray lookup/removal for QP/CQ lifecycle.

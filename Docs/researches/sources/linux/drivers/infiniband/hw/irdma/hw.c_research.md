# Research: sources/linux/drivers/infiniband/hw/irdma/hw.c

## Purpose
`hw.c` is the common IRDMA hardware-control implementation shared by the generation-specific front ends. It initializes and tears down the control hardware path, creates CQP/CCQ/CEQ/AEQ queues, creates HMC objects and PBLE resources, manages interrupt delivery, processes AEQ/CEQ/CQP completions, initializes runtime VSI/CM/PUDA resources, and wraps several CQP commands for MAC, ARP, APBVT, qhash, flush, and generated AE operations.

## Important APIs/Data Structures
- Public entry points: `irdma_ctrl_init_hw()`, `irdma_ctrl_deinit_hw()`, `irdma_rt_init_hw()`, `irdma_rt_deinit_hw()`, `irdma_initialize_hw_rsrc()`, `irdma_cqp_ce_handler()`, `irdma_next_iw_state()`, `irdma_manage_arp_cache()`, `irdma_manage_qhash()`, `irdma_hw_flush_wqes()`, `irdma_flush_wqes()`, and `irdma_gen_ae()`.
- Core objects are `struct irdma_pci_f`, `struct irdma_device`, `struct irdma_cqp`, `struct irdma_ccq`, `struct irdma_ceq`, and `struct irdma_aeq` from `main.h`.
- Static tables include resource limits and the ordered list of HMC object types.

## Control Flow
`irdma_ctrl_init_hw()` runs the control-plane sequence: save MSI-X info, allocate aligned DMA scratch/object memory, initialize `irdma_sc_dev`, create CQP, query features, configure/create HMC objects, allocate resource bitmaps/tables, create CCQ, create/configure CEQ0 and remaining CEQs, initialize PBLE chunks, and create/configure AEQ. `rf->init_state` tracks each successful step so `irdma_ctrl_deinit_hw()` can fall through cleanup in reverse order.

`irdma_rt_init_hw()` initializes VSI state from L2 parameters, sets up CM core and stats, creates ILQ/IEQ for iWARP, registers local MAC/IP state, creates cleanup workqueue, and records internally consumed resources. `irdma_rt_deinit_hw()` unwinds runtime resources using `iwdev->init_state`.

Interrupt handlers schedule tasklets. CEQ processing acknowledges CQs and dispatches normal CQs to verbs completion handlers, CQP CQ to the CQP workqueue, and ILQ/IEQ CQs to PUDA polling. AEQ processing updates QP state, handles connection/termination events, CQ errors, SRQ events, deferred CQP completions, and reset-triggering overflow.

## Dependencies
This file includes `main.h`, which brings in the local HMC, PBLE, CM, verbs, PUDA, and shared-core headers. It relies on generation-specific `rf->sc_dev.irq_ops`, CQP command builders/processors declared in `protos.h` and `main.h`, Linux DMA/workqueue/tasklet/IRQ APIs, and RDMA core objects.

## Integration Points
`i40iw_if.c`, `icrdma_if.c`, and `ig3rdma_if.c` allocate/configure `irdma_pci_f` and call the control/runtime init APIs. `hmc.c` and `pble.c` provide backing-store services during setup. Generation-specific hardware files fill register arrays, doorbells, stats maps, and IRQ operations consumed here.

## Risks
Initialization ordering is strict; using a queue before its backing memory, CQP, or interrupt vector is ready can fail hardware setup. Completion paths run in interrupt/tasklet/workqueue contexts and rely on QP/CQ table locks and reference helpers. Cleanup is state-driven, so an incorrect `init_state` can leak resources or destroy uninitialized objects. AEQ error handling can trigger resets and must avoid dereferencing already freed QP/CQ entries.

## Test/Build Signals
Build coverage should catch missing prototypes and generation ops. Runtime validation includes successful probe/remove across gen1/gen2/gen3 paths, HMC/PBLE/AEQ fallback allocation behavior, MSI-X shared/non-shared interrupt handling, CQP completion timeout/error logging, and stress on QP/CQ create/destroy while CEQ/AEQ events are arriving.

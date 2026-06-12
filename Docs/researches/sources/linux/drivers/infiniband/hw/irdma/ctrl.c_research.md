# Research: sources/linux/drivers/infiniband/hw/irdma/ctrl.c

## Purpose

`ctrl.c` implements the shared-code control plane for the Intel IRDMA hardware driver. It initializes device control structures, builds hardware work queue entries for the Control Queue Pair (CQP), creates and destroys QPs, CQs, SRQs, CEQs, AEQs, manages HMC/FPM resources, handles control completions and asynchronous events, updates QoS and statistics state, and packs iWARP/RoCE connection contexts into the exact little-endian formats expected by hardware.

The file is not a user-facing verbs layer. It is the low-level bridge between higher driver requests represented by `struct cqp_cmds_info` and hardware-visible WQEs, host contexts, doorbells, rings, and completion/event queues.

## Important APIs and Data Structures

Major exported or externally visible APIs include:

- `irdma_sc_dev_init()` initializes shared device control state, hardware attributes, register layout, firmware readiness, and hardware-generation callbacks.
- `irdma_sc_cqp_init()`, `irdma_sc_cqp_create()`, `irdma_sc_cqp_destroy()`, `irdma_sc_cqp_post_sq()`, and `irdma_sc_cqp_get_next_send_wqe_idx()` manage the control QP lifecycle and its send ring.
- `irdma_process_cqp_cmd()` and `irdma_process_bh()` provide the queued command-dispatch path into `irdma_exec_cqp_cmd()`.
- `irdma_sc_qp_init()`, `irdma_sc_qp_create()`, `irdma_sc_qp_modify()`, `irdma_sc_qp_destroy()`, `irdma_sc_qp_setctx()`, and `irdma_sc_qp_setctx_roce()` initialize QPs and encode iWARP/RoCE host contexts.
- `irdma_sc_cq_init()`, `irdma_sc_cq_destroy()`, `irdma_sc_cq_resize()`, `irdma_sc_ccq_init()`, `irdma_sc_ccq_create()`, and `irdma_sc_ccq_get_cqe_info()` cover completion queue setup and control completion decoding.
- `irdma_sc_srq_init()` plus CQP-dispatched SRQ create/modify/destroy helpers handle shared receive queues.
- `irdma_sc_ceq_init()`, `irdma_sc_process_ceq()`, `irdma_sc_cleanup_ceqes()`, `irdma_sc_aeq_init()`, `irdma_sc_get_next_aeqe()`, and `irdma_sc_repost_aeq_entries()` implement completion-event and asynchronous-event queues.
- `irdma_sc_init_iw_hmc()`, `irdma_cfg_fpm_val()`, `irdma_sc_static_hmc_pages_allocated()`, and SD update helpers query, configure, and commit HMC/FPM resource layout.
- `irdma_get_rdma_features()`, `irdma_vsi_stats_init()`, `sc_vsi_update_stats()`, and `irdma_update_stats()` handle feature discovery and hardware statistics.

Key structures used by this file are passed in from headers: `irdma_sc_dev`, `irdma_sc_cqp`, `irdma_sc_qp`, `irdma_sc_cq`, `irdma_sc_srq`, `irdma_sc_ceq`, `irdma_sc_aeq`, `irdma_sc_vsi`, `irdma_hmc_info`, `irdma_hmc_obj_info`, `irdma_hmc_fpm_misc`, `irdma_qp_host_ctx_info`, and `cqp_cmds_info`. The file also relies heavily on queue/ring members embedded in the UK-layer structures (`qp_uk`, `cq_uk`, `srq_uk`) and the CQP `scratch_array` used to return software context on completion.

## Control Flow

The normal control-command flow is: higher code fills `cqp_cmds_info`, calls `irdma_process_cqp_cmd()`, and the command either executes immediately under `dev->cqp_lock` or is appended to `dev->cqp_cmd_head` if the CQP ring is full or backlog exists. `irdma_process_bh()` drains that backlog later. `irdma_exec_cqp_cmd()` switches on `enum irdma_cqp_op_type` and calls the specific WQE builder. Each builder obtains a CQP WQE, writes payload qwords, issues `dma_wmb()`, writes the valid/opcode header, and optionally rings the CQP doorbell.

The CQP completion flow depends on bring-up phase and hardware generation. Early commands can poll CQP registers through `irdma_cqp_poll_registers()`. Once CCQ exists, `irdma_sc_ccq_get_cqe_info()` checks CQE polarity, reads error/opcode/scratch data, advances CQ and CQP rings, and increments completed operation counters. For Gen3, deferred and out-of-order completions are tracked in `ooo_avail` and `ooo_pnd`, with AE-driven cleanup available through `irdma_sc_cqp_def_cmpl_ae_handler()`.

Device bring-up starts with `irdma_sc_dev_init()`, then CQP setup, FPM query via `irdma_sc_init_iw_hmc()`, resource count selection in `irdma_cfg_fpm_val()`, FPM commit through `irdma_sc_cfg_iw_fpm()`, SD memory setup, CCQ/CEQ/AEQ creation, and later object creation commands. Shutdown reverses many of these objects through destroy commands and resets CQP/CCQ processing state.

QP setup is split between software initialization and hardware context packing. `irdma_sc_qp_init()` validates fragment counts and PBLE indices, initializes the UK QP, encodes SQ/RQ sizes, stores DMA addresses, and picks QoS state. `irdma_sc_qp_setctx()` packs iWARP/TCP fields; `irdma_sc_qp_setctx_roce()` dispatches to Gen2 or Gen3 RoCE packers. QP create/modify/destroy then submit CQP WQEs that reference the prepared host context and shadow area.

Event handling is ring/polarity driven. `irdma_sc_process_ceq()` returns CQ IDs from CEQEs and skips invalid CQ markers. `irdma_sc_get_next_aeqe()` decodes different AEQE bit layouts for Gen3 versus earlier hardware, annotates whether the event targets a QP/CQ/SRQ and SQ/RQ side, advances the AEQ ring, and flips polarity at wrap. Terminate handling builds iWARP terminate headers from AE information and offending packet data in Q2.

## Dependencies

This file directly includes `osdep.h`, `hmc.h`, `defs.h`, `type.h`, `ws.h`, and `protos.h`, plus Linux `etherdevice.h`. It depends on:

- Hardware bit definitions, ring macros, endian helpers, constants, and opcodes from `defs.h`.
- Register identifiers, masks, hardware-generation initialization helpers, HMC object IDs, and types from the included IRDMA headers.
- Linux kernel primitives: DMA coherent allocation, `readl()`/`writel()`, spinlocks, mutexes, atomics, lists, `FIELD_PREP()`/`FIELD_GET()`, endian conversion, delays, and memory barriers.
- UK-layer helpers such as `irdma_uk_qp_init()`, `irdma_uk_srq_init()`, `irdma_uk_cq_init()`, `irdma_uk_cq_resize()`, `irdma_qp_get_next_send_wqe()`, and `irdma_uk_qp_post_wr()`.
- Driver callbacks and helper routines declared outside this file, including work scheduler callbacks, virtual channel requests, AH/multicast helpers, terminate timers, and HMC SD commands.

## Integration Points

`irdma_exec_cqp_cmd()` is the central integration point: it maps software CQP operation IDs to the low-level WQE builders for QP, CQ, SRQ, AEQ, CEQ, memory registration, stats, work scheduler nodes, ARP/MAC/QHASH entries, FPM, HMC, AH, and multicast operations.

`defs.h` is tightly coupled to this file. Almost every WQE builder and context packer uses the field masks and ring macros from that header. Any hardware layout change requires synchronized updates to both files and to the structures supplying input fields.

The control queue, control CQ, CEQ, and AEQ integrate with interrupt/bottom-half processing through ring movement, polarity bits, doorbells, and completion/event decoding. HMC/FPM setup integrates with memory-management code through `hmc_info`, SD tables, PBLE counts, and function IDs. QoS integrates through `irdma_sc_vsi`, DCB/L2 parameters, and work-scheduler callbacks. Statistics integrate with gather buffers and hardware stat maps.

## Risks

The main risk is hardware-format drift. Most functions manually pack qwords using hard-coded byte offsets and masks. A wrong mask, offset, generation branch, or valid-bit ordering can create silent hardware misconfiguration.

CQP ring and completion accounting are concurrency-sensitive. `dev->cqp_lock`, `ooo_list_lock`, ring head/tail movement, `requested_ops`, and `completed_ops` must remain consistent across immediate execution, backlog processing, register polling, CCQ polling, deferred completion, and cleanup paths.

Generation-specific behavior is dense. Gen1, Gen2, Gen3, and Gen4 paths differ in queue context fields, AEQE layout, APBVT/FPM resources, local-memory support, IRD encoding, feature discovery, and CCQ/CQP register behavior. Changes need targeted validation on the intended hardware generation.

Many CQP WQE builders return `-ENOMEM` for ring-full/no-WQE conditions and `-EINVAL` for range or configuration errors. Callers must preserve scratch ownership and completion expectations when commands are queued or fail early.

Memory barriers are essential. The repeated pattern of writing WQE payloads, calling `dma_wmb()`, then setting the valid bit is required so hardware does not consume a partially initialized WQE. Completion readers similarly use `dma_rmb()` after polarity checks.

Terminate-header construction reads packet bytes from Q2 and infers protocol layer state. Bad offsets, malformed packet assumptions, or missing `q2_data_written` checks could misclassify QP events or send incorrect terminate messages.

## Test and Build Signals

Strong build signals include compiling this driver with all referenced masks, enum values, struct members, and helper prototypes available. Because the file has extensive generation branches, build coverage should include configurations where Gen1/Gen2 and Gen3/Gen4 code paths are compiled.

Runtime validation signals include successful device initialization, PE readiness polling, CQP creation, FPM query/commit, SD update, CCQ/CEQ/AEQ creation, QP/CQ/SRQ lifecycle commands, and clean teardown without CQP timeouts or ring-stall debug messages.

Control-path tests should watch for `-ETIMEDOUT`, `-EIO`, and `-EINVAL` returns from FPM, CQP poll, CQ/CEQ/AEQ init, and QP/SRQ/CQ creation. Debug hex dumps and `CQPERRCODES` reads are useful failure signals when hardware rejects a WQE.

Data-path-adjacent tests should cover iWARP and RoCE QP context setup, Gen3 remote atomics and SRQ fields, RTS AE generation, terminate handling, QoS suspend/resume on traffic-class changes, statistics gather/update including counter wrap, and deferred/out-of-order CQP completion handling.

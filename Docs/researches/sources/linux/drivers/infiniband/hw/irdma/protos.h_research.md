# Research: sources/linux/drivers/infiniband/hw/irdma/protos.h

## Purpose
`protos.h` is the shared-core prototype header for IRDMA control, HMC/FPM, stats, VSI, QoS, termination, CQP, and reference-management routines. It also defines common CQP completion timeout and flow-control constants used by implementation files.

## Important APIs/Data Structures
- Initialization and CQP helpers: `irdma_sc_dev_init()`, `irdma_sc_rt_init()`, `irdma_sc_cqp_post_sq()`, `irdma_sc_cqp_get_next_send_wqe()`, and `irdma_process_cqp_cmd()`.
- HMC/FPM helpers: `irdma_sc_init_iw_hmc()`, `irdma_sc_static_hmc_pages_allocated()`, `irdma_cfg_fpm_val()`, `irdma_get_rdma_features()`, and `free_sd_mem()`.
- Queue/event/stat helpers: CEQ/AEQ/stats CQP commands, VSI init/stats, CQ context add/remove, and hardware stats update.
- QoS/connection helpers: L2 parameter changes, QP suspend/resume, QoS add/remove, IEQ reinit, and termination handlers.

## Control Flow
The header has no executable control flow. It defines call boundaries between common setup (`hw.c`), HMC/PBLE management, queue processing, stats gathering, L2/QoS updates, and termination/event handling. Timeout constants guide CQP wait behavior in implementations outside this header.

## Dependencies
Function signatures reference many shared types from `type.h`, `hmc.h`, `main.h`, and related local headers, including `struct irdma_sc_dev`, `struct irdma_sc_cqp`, `struct irdma_sc_vsi`, `struct irdma_sc_qp`, `struct irdma_update_sds_info`, and stats/QoS structures.

## Integration Points
`hmc.c`, `pble.c`, hardware files, and `hw.c` include or indirectly consume this header. It is the main declaration source for CQP commands used during HMC setup, CEQ/AEQ creation, stats, work-scheduler nodes, and device feature discovery.

## Risks
Because this header spans many subsystems, prototype changes can break multiple translation units. Duplicate declarations with `osdep.h` for some CQP/HMC hooks require signatures to stay identical. Timeout constants affect command completion behavior and can influence reset or error paths.

## Test/Build Signals
Build signals include prototype drift, incomplete types, and duplicate declaration mismatches. Runtime signals include successful CQP command posting/completion, feature and FPM setup, stats init/gathering, QP suspend/resume during TC changes, and termination event handling.

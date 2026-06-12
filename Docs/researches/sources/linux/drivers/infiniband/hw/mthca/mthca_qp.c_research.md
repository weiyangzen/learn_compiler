# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_qp.c

## Purpose
This file implements MTHCA queue pair lifecycle, state transitions, query/modify operations, work queue buffer setup, send/receive posting, special QPs, and async QP events.

## Important APIs and Data Structures
Firmware-facing structures include `struct mthca_qp_path`, `struct mthca_qp_context`, and `struct mthca_qp_param`. Public APIs include `mthca_query_qp()`, `mthca_modify_qp()`, `mthca_alloc_qp()`, `mthca_alloc_sqp()`, `mthca_free_qp()`, Tavor/Arbel post-send/receive functions, `mthca_free_err_wqe()`, and QP table init/cleanup.

## Control Flow
Allocation maps mem-free QP/EQP/RDB table chunks, computes queue sizes and WQE strides, allocates/registers kernel buffers when not userspace-owned, initializes ring links, allocates doorbell records on Arbel, and inserts the QP into the lookup array. Modify validates RDMA state transitions, fills firmware context fields from `ib_qp_attr`, issues `mthca_MODIFY_QP()`, updates cached state, and handles QP0 port bring-up/close. Posting functions build WQEs from work requests, check ring overflow, set transport-specific segments, store WR IDs, order descriptor writes with `wmb()`, and ring either MMIO doorbells or doorbell records.

## Dependencies
The file depends on RDMA verbs/cache/packing helpers, `mthca_cmd.h`, `mthca_memfree.h`, `mthca_wqe.h`, CQ cleanup helpers, AH helpers, PD/MR state, and firmware commands such as `QUERY_QP`, `MODIFY_QP`, and `CONF_SPECIAL_QP`.

## Integration Points
`mthca_provider.c` exposes these functions as QP verbs and selects Tavor or Arbel post handlers. CQ code consumes `mthca_free_err_wqe()` during error completion handling. SRQ and multicast paths reference QP numbers and SRQ attachment state.

## Risks
Ring accounting and doorbell ordering are hardware-sensitive. The code contains comments noting missing state checks in post paths, so callers/RDMA core must prevent invalid posting. Special QP header construction depends on cached P_Key/Q_Key and privileged PD no-translation MR. Incorrect variant selection breaks WQE format and doorbells.

## Test and Build Signals
Runtime tests should cover RC/UC/UD QP create, modify through RESET/INIT/RTR/RTS/ERR, send and receive posting, SQ/RQ overflow, special QP creation, path migration, and destroy under async events. Build should include both mem-free and Tavor variants.

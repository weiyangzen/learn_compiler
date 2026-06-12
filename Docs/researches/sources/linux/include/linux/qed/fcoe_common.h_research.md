# Research: sources/linux/include/linux/qed/fcoe_common.h

## Purpose
`fcoe_common.h` defines the FCoE firmware ABI for QED storage offload. It covers FCP payload layouts, DIF/DIX protection metadata, FCoE task contexts, connection offload/termination ramrods, statistics, work queue entries, completion statuses, and doorbell data.

## Important APIs/Data Structures
- Protection metadata: `struct protection_info_ctx`, `union protection_info_union_ctx`, `union fcoe_dix_desc_ctx`, `struct xfrqe_prot_flags`, and DIF-related flags.
- FCP payloads: `struct fcoe_fcp_cmd_payload`, `struct fcoe_fcp_rsp_payload`, `struct fcoe_fcp_xfer_payload`, and padded variants.
- Task contexts: storm-specific task state/aggregation structures and `struct fcoe_task_context`.
- Connection/control ramrods: `struct fcoe_conn_offload_ramrod_data`, `struct fcoe_conn_terminate_ramrod_data`, and `struct fcoe_init_func_ramrod_data`.
- Work/completion state: `struct fcoe_wqe`, `enum fcoe_sqe_request_type`, `enum fcoe_task_type`, `enum fcoe_completion_status`, `struct fcoe_rx_stat`, `struct fcoe_tx_stat`, and `struct fcoe_db_data`.

## Control Flow
This header represents the FCoE offload lifecycle at the firmware boundary. Function initialization establishes queue and buffer parameters, connection offload ramrods configure FC identifiers and queue state, WQEs describe per-task SCSI/FCP work, storm contexts track task progress, and completions/statuses report task or connection results.

## Dependencies
It uses Linux integer/endian types and common QED HSI primitives such as `struct regpair` and doorbell concepts. It also defines `struct fc_addr_nw`, which is referenced by `qed_fcoe_if.h` offload parameters.

## Integration Points
- `qed_fcoe_if.h` exposes public operations that allocate task blocks and pass `qed_fcoe_params_offload`; those operations map down to the ramrod and task formats here.
- LL2 is used by the FCoE public ops for discovery/control traffic, while this header handles firmware-facing storage offload state.
- Common DIF/PI context concepts overlap with storage definitions in `common_hsi.h` and other storage protocol headers.

## Risks
- Fibre Channel identifiers, WWN-derived state, and FCP payload lengths must match network byte order and firmware layout expectations.
- DIF/DIX flags are dense and easy to misconfigure, producing silent data-integrity errors.
- Task context structures are storm-specific; reusing fields across storms without matching firmware meaning is unsafe.
- Queue thresholds and BDQ parameters must stay consistent with public PF parameters and runtime allocations.

## Test/Build Signals
- Build signal is successful inclusion by FCoE client code and public interface headers.
- Runtime validation should exercise function init, connection offload, task submission, ABTS/cleanup, completion status handling, and statistics reads.
- Storage integrity tests with DIF/DIX enabled are important because compile-time checks cannot validate protection metadata semantics.

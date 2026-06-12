# Research: sources/linux/drivers/infiniband/core/cm_trace.h

## Purpose

`cm_trace.h` declares tracepoints for the RDMA/InfiniBand Connection Manager. It provides symbolic printing for CM states, LAP states, reject reasons, and detailed event records for CM sends, duplicate handling, errors, and unexpected protocol states.

## Important APIs and Data Structures

- `TRACE_SYSTEM ib_cma` names the trace subsystem.
- `IB_CM_STATE_LIST`, `IB_CM_LAP_STATE_LIST`, and `IB_CM_REJ_REASON_LIST` define enum-to-string mappings and register enum values with the tracing system.
- `show_ib_cm_state()`, `show_ib_cm_lap_state()`, and `show_ib_cm_rej_reason()` print symbolic trace values.
- `DECLARE_EVENT_CLASS(icm_id_class)` captures `cm_id`, local/remote IDs, CM state, and LAP state.
- `DEFINE_CM_SEND_EVENT(name)` creates common send tracepoints, including `icm_send_req`, `icm_send_rep`, `icm_send_dup_req`, `icm_send_dup_rep`, `icm_send_rtu`, `icm_send_mra`, `icm_send_sidr_req`, `icm_send_sidr_rep`, `icm_send_dreq`, and `icm_send_drep`.
- `TRACE_EVENT(icm_send_rej)` records reject sends with reason.
- `DEFINE_CM_ERR_EVENT(name)` creates stateful error tracepoints for failures such as RTU send, establish, no listener, DREP send, unknown DREQ/REJ/MRA, MRA preparation, and QP attribute initialization.
- `icm_local_class` and `icm_remote_class` define compact local/remote ID events such as `icm_issue_rej`, `icm_issue_drep`, `icm_staleconn_err`, `icm_no_priv_err`, `icm_remote_no_priv_err`, and `icm_insert_failed_err`.
- Specific trace events `icm_send_rep_err`, `icm_rep_unknown_err`, `icm_handler_err`, and `icm_mad_send_err` capture extra fields not covered by the common classes.

## Control Flow

`cm.c` calls generated `trace_icm_*()` helpers at important decision points:

1. Send APIs and duplicate response handlers trace outgoing CM messages.
2. Reject and DREP issue paths trace direct protocol responses.
3. Error paths trace unexpected state, missing CM IDs, stale connections, failed remote insertions, and MAD send failures.
4. QP attribute initialization errors trace the current CM ID state.

At build time, this header is included normally by users of trace declarations and included with `CREATE_TRACE_POINTS` by `cm_trace.c` to emit definitions.

## Dependencies

- Linux tracepoint macros from `<linux/tracepoint.h>`.
- Public CM types from `<rdma/ib_cm.h>`.
- RDMA trace formatting helpers from `<trace/misc/rdma.h>`, including CM event and WC status string printers.
- Trace include path settings at the bottom point `TRACE_INCLUDE_PATH` to `../../drivers/infiniband/core` and `TRACE_INCLUDE_FILE` to `cm_trace`.

## Integration Points

- Provides diagnostics for the CM state machine in `cm.c`.
- Exposes stable trace events to ftrace, perf, and eBPF tooling under the `ib_cma` trace system.
- Event payloads include numeric CM IDs and symbolic state strings, making them useful for correlating protocol transitions with MAD traffic and failures.
- The reject reason mapping mirrors public `enum ib_cm_rej_reason`, while state mappings mirror public `enum ib_cm_state` and `enum ib_cm_lap_state`.

## Risks

- Trace enum lists must stay synchronized with public CM enums; missing values produce misleading symbolic output.
- The trace subsystem name is `ib_cma`, so changing it would affect existing observability tools.
- Some trace events record `cm_id` as a raw pointer for eBPF scripts; consumers should not treat it as a stable long-term object identity beyond trace correlation.
- Tracepoint ABI changes can affect external tooling even when CM behavior remains unchanged.

## Test and Build Signals

- Build success validates trace macro syntax, include path settings, and enum symbol availability.
- Enabling `ib_cma` trace events during CM traffic should show send, duplicate, reject, and error records.
- Tests or manual tracing should verify `show_ib_cm_state()`, `show_ib_cm_lap_state()`, `show_ib_cm_rej_reason()`, `rdma_show_ib_cm_event()`, and `rdma_show_wc_status()` produce meaningful symbolic output.

# Research: sources/linux/drivers/infiniband/core/cma_trace.h

## Purpose

`cma_trace.h` declares tracepoints for the RDMA Connection Manager. It captures CM ID state, addresses, TOS, QP numbers, CM event types, callback results, and device add/remove events for diagnostics.

## Important APIs/Data Structures

- `TRACE_SYSTEM rdma_cma` names the trace subsystem.
- `cma_fsm_class` is a reusable event class for simple CM ID events that include CM resource ID, TOS, source address, and destination address.
- `DEFINE_CMA_FSM_EVENT` creates events such as `cm_send_rtu`, `cm_send_rej`, `cm_prepare_mra`, `cm_send_sidr_req`, `cm_send_sidr_rep`, `cm_disconnect`, `cm_sent_drep`, `cm_sent_dreq`, and `cm_id_destroy`.
- `cm_id_attach` records when a CMA ID attaches to an IB device.
- `cma_qp_class` and `DEFINE_CMA_QP_EVENT` cover QP-oriented events such as `cm_send_req`, `cm_send_rep`, and `cm_qp_destroy`.
- `cm_qp_create` records PD ID, QP type, work request capacities, QP number, result code, addresses, and TOS.
- `cm_req_handler`, `cm_event_handler`, and `cm_event_done` record inbound low-level CM events, translated RDMA CM events, statuses, and consumer callback results.
- `cma_client_class` defines `cm_add_one` and `cm_remove_one` for RDMA device client lifecycle.

## Control Flow

The header is included by `cma.c` in declaration mode so calls to generated `trace_cm_*` helpers compile. It is included by `cma_trace.c` after `CREATE_TRACE_POINTS`, causing the same definitions to expand into tracepoint storage and registration metadata.

Each tracepoint copies fixed-size address storage from `id_priv->id.route.addr`, records resource IDs from restrack, and formats events through helpers from `<trace/misc/rdma.h>` such as `rdma_show_cm_event` and `rdma_show_ib_cm_event`. QP type symbolic formatting is built with local macros over the IB QP enum list.

## Dependencies

- Linux tracepoint API and trace macro conventions.
- `trace/misc/rdma.h` for RDMA event formatting helpers.
- `struct rdma_id_private`, `struct rdma_cm_event`, `struct ib_device`, `struct ib_pd`, and `struct ib_qp_init_attr`.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE cma_trace` require the build system to expose the source directory correctly for trace generation.

## Integration Points

- Every tracepoint is emitted from `cma.c`; no independent runtime logic exists here.
- The trace data uses restrack IDs, so it correlates with RDMA resource tracking and user-visible diagnostics.
- The event names and fields become part of the kernel tracing ABI expected by debugging tools and scripts.

## Risks

- Tracepoints dereference private fields; callers must pass initialized `rdma_id_private` objects and, for QP creation, valid PD/init attributes.
- Address payloads are copied as `sockaddr_in6`-sized arrays and printed with `%pISpc`; unusual address families rely on this generic formatting.
- Changing tracepoint field names or print formats can break existing observability tooling.
- The local QP type enum list must stay aligned with `include/rdma/ib_verbs.h`.

## Test/Build Signals

- Build validates trace macro syntax, type completeness, and include path configuration.
- Runtime validation can enable `rdma_cma:*` events and exercise QP creation, connection request/response, disconnect, device add/remove, and callback failure paths.
- Trace output should show CM IDs, source/destination addresses, TOS, event names, statuses, and QP numbers without format warnings.

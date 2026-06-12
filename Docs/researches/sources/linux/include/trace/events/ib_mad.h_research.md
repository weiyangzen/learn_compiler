# Research: sources/linux/include/trace/events/ib_mad.h

## Purpose
`ib_mad.h` defines InfiniBand MAD tracepoints for send, receive, agent lifecycle, and OPA/IB SMI handling.

## Important APIs/data structures
- `TRACE_SYSTEM` is `ib_mad`.
- Trace events: `ib_mad_send_done_handler`, `ib_mad_recv_done_handler`, `ib_mad_error_handler`, `ib_mad_ib_send_mad`, `ib_mad_send_done_resend`, `ib_mad_recv_done_agent`, `ib_mad_send_done_agent`, `ib_mad_create_agent`, `ib_mad_unregister_agent`, `ib_mad_handle_opa_smi`, `ib_mad_handle_out_opa_smi`, `ib_mad_handle_ib_smi`, `ib_mad_handle_out_ib_smi`
- Event classes/templates: `ib_mad_send_template`, `ib_mad_agent_template`, `ib_mad_opa_smi_template`, `ib_mad_opa_ib_template`
- Event classes snapshot MAD header fields, QP/port metadata, work request ids, status, agent pointers, OPA route data, and management class information.

## Control flow
RDMA MAD code emits traces at send submission, completion/error/resend, receive completion, agent create/unregister, and SMI handling paths.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `rdma/ib_mad.h`, `trace/define_trace.h`
- Includes `rdma/ib_mad.h` and `linux/tracepoint.h`; relies on RDMA MAD structures and OPA/IB header layouts.

## Integration points
Integrated with the RDMA MAD layer to diagnose subnet management traffic and agent behavior.

## Risks
MAD traces expose low-level fabric management data; template fields must match IB/OPA header versions.

## Test/build signals
Build signal is RDMA MAD structure compatibility; runtime signal is `events/ib_mad/*` during MAD send/receive and agent operations.

# Research: sources/linux/include/trace/events/ib_umad.h

## Purpose
`ib_umad.h` defines user MAD tracepoints for UMAD writes and read completions.

## Important APIs/data structures
- `TRACE_SYSTEM` is `ib_umad`.
- Trace events: `ib_umad_write`, `ib_umad_read_recv`, `ib_umad_read_send`
- Event classes/templates: `ib_umad_template`
- The template records port, service level, path bits, GRH presence, id, status, timeout, retries, length, QPN/QKey, LID, GID, PKey index, and management class.

## Control flow
UMAD emits write traces when user space submits a MAD and read traces when receive/send completions are delivered back.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; relies on UMAD packet/header fields supplied by the RDMA user MAD implementation.

## Integration points
Helps correlate userspace RDMA management traffic with kernel MAD handling.

## Risks
Large address/header context is compact but still sensitive for fabric diagnostics; typo-like field names such as retries must follow source ABI fields.

## Test/build signals
Build checks UMAD trace prototypes; runtime signal is `events/ib_umad/*` while using `/dev/infiniband/umad*`.

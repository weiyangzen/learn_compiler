# Research: sources/linux/include/trace/events/sctp.h

## Purpose
This header defines SCTP transport and association probe tracepoints. It records path state, congestion-window values, peer receive window, ports, mark, MTU, and outstanding data for SCTP diagnostics.

## Important APIs/data structures
The generated APIs are `trace_sctp_probe_path()` and `trace_sctp_probe()`. `sctp_probe_path` takes `struct sctp_transport *` and `struct sctp_association *` and records the association pointer, primary-path flag, peer address, path state, `cwnd`, `ssthresh`, `flight_size`, `partial_bytes_acked`, and `pathmtu`. `sctp_probe` takes endpoint, association, and chunk pointers, then records socket mark, bind/peer ports, path MTU, receive window, and unacknowledged data.

## Control flow
SCTP code calls these tracepoints around path and association state changes. The tracepoint copies the SCTP address bytes into a fixed array and reads congestion and flow-control counters at the time of the probe. `sctp_probe` extracts the current SKB from the chunk to capture the packet mark.

## Dependencies
The header includes `<net/sctp/structs.h>` for SCTP endpoint, association, transport, chunk, address, and SKB relationships, plus `<linux/tracepoint.h>`. It assumes `chunk->skb`, `asoc->peer`, and transport fields are valid at the call site.

## Integration points
The tracepoints integrate with the SCTP stack and tracing tools under `sctp:*`. They support correlation between association identity, selected primary path, congestion control, MTU, receive window, and data flight size.

## Risks
The association is printed as a pointer-derived identifier, which is useful for correlation but not stable across lifetimes. The transport address copy must match `union sctp_addr` layout. Calling `sctp_probe` with a null or partially initialized chunk/SKB would be unsafe.

## Test/build signals
Build signals are generated `trace_sctp_probe*` functions with SCTP structures available. Runtime signals include readable `%pISpc` addresses, primary-path markers on one transport, and plausible changes in cwnd, ssthresh, flight size, MTU, receive window, and unacknowledged data during SCTP traffic.

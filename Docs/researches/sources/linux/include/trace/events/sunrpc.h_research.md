# Research: sources/linux/include/trace/events/sunrpc.h

## Purpose
This header defines the main SUNRPC trace event catalog. It covers RPC client lifecycle, task scheduling, request/reply handling, XDR buffer diagnostics, socket transport state, retransmission/congestion, rpcbind/portmap operations, TLS policy events, server request processing, service transport lifecycle, svc socket behavior, cache/register helpers, and unregister paths.

## Important APIs/data structures
The generated APIs are numerous and grouped by event classes/macros: `rpc_xdr_*` buffer events, `rpc_clnt_*` lifecycle/error events, `rpc_task_*` status/running/queued events, `rpc_request`, `rpc_failure`, `rpc_reply_*`, `rpc_buf_alloc`, `rpc_call_rpcerror`, `rpc_stats_latency`, `rpc_xdr_overflow`, `rpc_xdr_alignment`, `xs_*` socket events, `xprt_*` lifetime/lock/congestion/transmit events, `rpcb_*` and `pmap_*` registration events, `rpc_tls_*`, `svc_*` server processing/XDR/transport/thread/deferred events, `svcsock_*` events, cache events, register events, and `svc_unregister`.

The file exports symbolic enums for socket types, address families, transport-security policies, RPC auth status values, and service return values. Payloads use `struct rpc_task`, `rpc_clnt`, `rpc_xprt`, `xdr_buf`, socket addresses, request IDs, program/version/procedure numbers, status codes, latency values, service request metadata, and transport state.

## Control flow
Client-side RPC code emits events while creating clients, queuing/running tasks, sending requests, receiving replies, allocating buffers, handling errors, and moving data through socket transports. Server-side code emits events while authenticating, processing, encoding/decoding XDR, enqueueing/dequeueing transports, accepting sockets, allocating arguments, handling deferred requests, and registering services.

## Dependencies
The header includes SUNRPC scheduler/client/server/transport headers, TCP state names, `<linux/net.h>`, `<linux/tracepoint.h>`, `<trace/misc/sunrpc.h>`, and later `<trace/events/net_probe_common.h>`. It depends on SUNRPC structure layouts, address-string arrays, XDR buffers, socket transport internals, and service request types.

## Integration points
These tracepoints integrate with NFS and other SUNRPC users, RPC client/server core code, socket transports, rpcbind, TLS support, ftrace, perf, and BPF. They are the primary in-kernel observability contract for correlating RPC task IDs, client IDs, XIDs, transport IDs, peer addresses, XDR buffer layout, and service-side request handling.

## Risks
The file is large and spans client, transport, and server subsystems; field or enum changes can break external tracing scripts. It records server names, addresses, program names, auth status, and buffer pointers/lengths, which may be sensitive. Some symbolic lists are documented as incomplete and need maintenance when new enum values matter.

## Test/build signals
Build signals include successful expansion of all event classes and helper macros, especially string/address formatting from SUNRPC and net probe helpers. Runtime signals include coherent client task/request/reply sequences, transport connect/transmit/retransmit traces, server authenticate/process/send traces, and readable tracingfs format files under `sunrpc:*`.

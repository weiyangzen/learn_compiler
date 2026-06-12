# Research: sources/linux/net/sunrpc/stats.c

## Purpose
`stats.c` exposes generic SunRPC client and server statistics through `/proc/net/rpc` and maintains per-operation client I/O metrics. It formats protocol counters, allocates metrics arrays, aggregates child-client metrics, and creates/removes per-net proc entries.

## Important APIs/Data Structures
- `struct rpc_stat` and `struct svc_stat` hold program-level counters and procedure count tables.
- `struct rpc_iostats` stores per-operation operation counts, retransmissions, timeouts, byte counts, queue time, RTT, execution time, and error counts.
- `rpc_proc_ops` backs client proc files via `rpc_proc_show`.
- Exported APIs include `svc_seq_show`, `rpc_alloc_iostats`, `rpc_free_iostats`, `rpc_count_iostats_metrics`, `rpc_count_iostats`, `rpc_clnt_show_stats`, `rpc_proc_register`, `rpc_proc_unregister`, `svc_proc_register`, and `svc_proc_unregister`.

## Control Flow
Client `/proc/net/rpc/<program>` reads call `rpc_proc_show`, which prints network counters, RPC counters, and per-procedure counters for each present RPC program version. Server proc output can call `svc_seq_show`, which prints server network counters, bad request counters, and per-procedure per-CPU totals.

Client I/O metrics are allocated as an array sized to `cl_maxproc`, each with its own spinlock. When an RPC task completes, `rpc_count_iostats` indexes by the procedure stat index and calls `rpc_count_iostats_metrics`; that function accumulates task and request timing/byte fields while holding the metric lock and emits a latency tracepoint.

`rpc_clnt_show_stats` prints transport stats via each xprt's `print_stats` method, then aggregates per-op metrics across the client and its parent chain before formatting them. Proc directory setup is per net namespace through `rpc_proc_init` and `rpc_proc_exit`.

## Dependencies
The file depends on procfs, seq_file, per-CPU counters from server version objects, RPC client/xprt iteration, task/request metric fields, tracepoints, and `sunrpc_net.proc_net_rpc`.

## Integration Points
- `sunrpc_syms.c` creates and destroys `/proc/net/rpc` for each network namespace.
- RPC programs register proc entries through `rpc_proc_register` or `svc_proc_register`.
- `sched.c` calls metrics accounting from task completion unless task callbacks provide their own counter hook.
- Transport implementations provide `xprt->ops->print_stats` used by `rpc_clnt_show_stats`.

## Risks
- Proc output assumes callers keep output within a page-sized read in service-specific wrappers.
- Per-op indexing relies on valid `p_statidx` values and a metrics array sized for all procedures.
- Aggregating parent-client metrics can double count if client hierarchy semantics change.
- Metrics use spinlocks per operation, but transport stats printing depends on each xprt implementation's own synchronization.

## Test/Build Signals
- Build signals include procfs APIs, seq operations, and exported symbol linkage.
- Runtime signals include creation of `/proc/net/rpc`, readable client and service stats files, increasing procedure counters after calls, and plausible iostats timing/byte values.
- Edge tests should cover clients with no metrics, missing version tables, cloned clients with parent metrics, and proc unregister during namespace teardown.

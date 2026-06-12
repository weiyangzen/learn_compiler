# Research: sources/linux/include/linux/sunrpc/metrics.h

## Purpose
Declares per-RPC-client I/O statistics used to expose operation counts, retransmits, timeouts, byte counts, and latency measurements.

## Important APIs/data structures
`struct rpc_iostats` stores operation counters, byte counters, queue/RTT/execution time totals, and error status counts under `om_lock`. APIs allocate/free stats, count task I/O metrics, and display client stats when procfs is enabled; disabled builds provide no-op stubs.

## Control flow
RPC tasks update the procedure-indexed metrics array as calls complete. Procfs display samples accumulated counters without resetting them so monitoring tools can compute rates over intervals.

## Dependencies
Depends on seq files, ktime, spinlocks, `struct rpc_task`, `struct rpc_clnt`, and `CONFIG_PROC_FS`.

## Integration points
Used by RPC clients and NFS statistics reporting through procfs and monitoring tools.

## Risks
Counters are lock-protected but not per-CPU, so high-volume paths must avoid excessive contention. Consumers must treat values as monotonically accumulating samples.

## Test/build signals
Procfs-enabled and disabled builds, `/proc` RPC/NFS stats output, retransmit/timeout accounting under network loss, and monitoring-tool deltas are useful signals.

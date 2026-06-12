# Research: sources/linux/lib/test_workqueue.c

## Purpose

`test_workqueue.c` is a stress/performance benchmark for unbound workqueues. It measures `queue_work()` throughput and enqueue latency percentiles across multiple workqueue affinity scopes.

## Important APIs and Data Structures

- Module parameters: `nr_threads` selects worker kthreads and `wq_items` selects work items queued per thread.
- `bench_wq` is an unbound `WQ_SYSFS` workqueue named `bench_wq`.
- `struct thread_ctx` stores a per-thread completion, one `work_struct`, latency array, CPU, and item count.
- `set_affn_scope()` writes scope names to `/sys/bus/workqueue/devices/bench_wq/affinity_scope`.
- `run_bench()` owns allocation, kthread setup, timing, latency aggregation, sorting, and logging.

## Control Flow

`test_workqueue_init()` validates `wq_items`, creates the unbound sysfs-visible workqueue, and runs `run_bench()` for `cpu`, `smt`, `cache_shard`, `cache`, `numa`, and `system` scopes. Each benchmark sets the affinity scope, creates one bound kthread per selected online CPU, releases all threads through a completion, and has each thread repeatedly initialize and queue a work item, record enqueue latency, and wait for the work callback to complete. After all threads finish, the code flushes the workqueue, stops kthreads, merges/sorts latency samples, logs throughput plus p50/p90/p95 latencies, and frees allocations. The module destroys the workqueue and returns `-EAGAIN` so it does not remain loaded.

## Dependencies

The module depends on workqueues, kthreads, completions, atomics, CPU masks, sorting, kernel file writes, and kvmalloc-backed latency buffers. It relies on the workqueue sysfs affinity-scope interface provided by `WQ_SYSFS`.

## Integration Points

The primary integration points are `alloc_workqueue()`, `queue_work()`, `flush_workqueue()`, `destroy_workqueue()`, kthread CPU binding, and the workqueue sysfs device attribute for affinity scope. Its output is intended for performance comparison rather than a strict correctness suite.

## Risks

The benchmark writes to a sysfs attribute from kernel context, so failures to expose or open that path abort individual benchmark runs. Large `nr_threads * wq_items` values can allocate substantial memory. The code ignores `run_bench()` return values in the scope loop, so a failed scope may only be visible in logs. Percentile indexing assumes at least one total item.

## Test and Build Signals

Build success requires recent workqueue affinity-scope support and the listed kernel APIs. Runtime signal is kernel log output showing items/sec and latency percentiles per scope. The final init return is deliberately `-EAGAIN`, which unloads the module after benchmarking and should not be interpreted as benchmark failure by itself.

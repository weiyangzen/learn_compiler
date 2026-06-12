# Research: sources/linux/block/blk-rq-qos.c

## Purpose
Implements the generic request-queue QoS framework helpers used by policies such as writeback throttling and latency controllers. It provides callback fan-out, throttling wait logic, dynamic depth scaling primitives, and attach/detach helpers for per-queue rq-qos instances.

## Important APIs/data structures
Important entry points are `rq_wait_inc_below()`, `rq_qos_wait()`, `rq_depth_calc_max_depth()`, `rq_depth_scale_up()`, `rq_depth_scale_down()`, `rq_qos_add()`, `rq_qos_del()`, and `rq_qos_exit()`. Core structures are `struct rq_qos`, `struct rq_wait`, `struct rq_depth`, and the internal `struct rq_qos_wait_data`. The `__rq_qos_*` functions walk chained `struct rq_qos` instances and invoke policy callbacks such as `throttle`, `track`, `issue`, `done`, `cleanup`, and `queue_depth_changed`.

## Control flow
The callback helpers iterate the linked rq-qos chain and invoke whichever operation a policy implements. `rq_depth_*` computes or adjusts the effective maximum queue depth based on device depth, default depth, and a signed scaling step. `rq_qos_wait()` tries to acquire inflight capacity immediately; if that fails, it queues an exclusive waiter whose wake function only succeeds when the policy-specific `acquire_inflight_cb` grants a token, guaranteeing forward progress for the first waiter. Registration is serialized by `q->rq_qos_mutex`: `rq_qos_add()` freezes the queue, verifies that the given qos ID is not already attached, prepends the policy to `q->rq_qos`, and sets `QUEUE_FLAG_QOS_ENABLED`; `rq_qos_del()` removes one node under the same freeze discipline; `rq_qos_exit()` iteratively calls each policy's `->exit()` and clears the queue flag.

## Dependencies
Depends on block queue/request definitions, wait queues, atomics, and blk-mq freeze helpers. It also includes `blk-mq-debugfs.h` because policies can expose debugfs attributes through their ops table.

## Integration points
The inline wrappers in `blk-rq-qos.h` and the blk-mq submission/completion paths call into this file. Concrete policies such as WBT and I/O latency plug into `struct rq_qos_ops`. Queue depth updates from `blk-settings.c` feed back through `rq_qos_queue_depth_changed()`.

## Risks
The wait/wake path is subtle: the wake function conditionally consumes a token and manually removes the wait entry to avoid stale waitqueue state and use-after-free races. Registration freezes the queue to guarantee no in-flight I/O while modifying the chain; bypassing that discipline would make policy callbacks race with request processing. Depth scaling is policy-neutral but easy to misuse if callers assume it represents absolute device capacity rather than a throttled working limit.

## Test/build signals
Build signals include generic linkage for rq-qos policies and queue code. Runtime confidence comes from successful registration of WBT/latency policies, stable throttling behavior under pressure, and correct queue-depth adaptation when device depth changes. There are no self-tests in this file; policy behavior is validated through higher-level block I/O workloads.

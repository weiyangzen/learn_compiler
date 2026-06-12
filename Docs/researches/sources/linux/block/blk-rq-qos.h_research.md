# Research: sources/linux/block/blk-rq-qos.h

## Purpose
Declares the generic request QoS framework interface and provides inline wrappers that guard rq-qos callback invocation on queue flags and request type.

## Important APIs/data structures
Defines `enum rq_qos_id`, `struct rq_wait`, `struct rq_qos`, `struct rq_qos_ops`, and `struct rq_depth`. Important inline/query helpers are `rq_qos_id()`, `wbt_rq_qos()`, `iolat_rq_qos()`, and `rq_wait_init()`. Important wrappers are `rq_qos_cleanup()`, `rq_qos_done()`, `rq_qos_issue()`, `rq_qos_requeue()`, `rq_qos_done_bio()`, `rq_qos_throttle()`, `rq_qos_track()`, `rq_qos_merge()`, and `rq_qos_queue_depth_changed()`.

## Control flow
This header establishes the call contract. Callers look up policies by ID or walk the list through the wrappers. Each wrapper first checks `QUEUE_FLAG_QOS_ENABLED` and `q->rq_qos`, then calls the corresponding `__rq_qos_*` helper. The bio-oriented helpers also set or inspect `BIO_QOS_THROTTLED` / `BIO_QOS_MERGED` flags so completion can be routed back through qos logic even for stacked devices. `rq_qos_done()` skips passthrough requests, matching the expectation that rq-qos policies generally track normal block traffic.

## Dependencies
Includes block core headers, atomics, wait queues, `linux/blk-mq.h`, and `blk-mq-debugfs.h`. It depends on request, bio, and queue flag definitions from the broader block layer.

## Integration points
Consumed directly by blk-mq submission/completion code, by rq-qos policy implementations, and by sysfs/debugfs-adjacent code that needs policy-specific handles. The comments on `rq_qos_done_bio()` explicitly acknowledge stacked block-device configurations where a bio can carry QoS flags even if the current queue does not expose rq-qos.

## Risks
The inline wrappers encode policy visibility and filtering rules, so mistakes here affect all rq-qos users. In particular, the `done_bio` path must tolerate stacked-device topology correctly, and the queue-flag checks must stay aligned with how policies are registered or removed under freeze.

## Test/build signals
Strong build coverage comes from broad inclusion by block core and rq-qos policy code. Runtime signals are correct throttling/merge/completion callbacks and the absence of crashes when bios traverse stacked devices with mixed QoS enablement.

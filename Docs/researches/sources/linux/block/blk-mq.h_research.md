# Research: sources/linux/block/blk-mq.h

## Purpose
Provides blk-mq internal declarations shared by block-layer implementation files. It defines software-queue context structures, tag constants, allocation helpers, queue mapping helpers, sysfs/debugfs hooks, and prototypes for request/tag management routines implemented across the blk-mq subsystem.

## Important APIs/data structures
The main data structures are `struct blk_mq_ctxs`, `struct blk_mq_ctx`, and `struct blk_mq_alloc_data`. Important inline helpers include `blk_mq_map_queue_type()`, `blk_mq_get_hctx_type()`, `blk_mq_map_queue()`, `blk_mq_default_nr_requests()`, `__blk_mq_get_ctx()`, `blk_mq_get_ctx()`, `bt_wait_ptr()`, `blk_mq_tag_busy()`, and `blk_mq_tag_idle()`. Declared APIs cover submission/polling (`blk_mq_submit_bio()`, `blk_mq_poll()`), queue lifecycle (`blk_mq_exit_queue()`, `blk_mq_release()`), sysfs registration, request-tag allocation/freeing, and tag iteration.

## Control flow
This header mostly defines routing decisions rather than long control flow. Callers derive an `enum hctx_type` from request flags via `blk_mq_get_hctx_type()`, then map a CPU/software queue to a hardware queue through `blk_mq_map_queue_type()` or `blk_mq_map_queue()`. Allocation paths fill `struct blk_mq_alloc_data` and then call the tag helpers declared here. Shared-tag accounting is mediated by `blk_mq_tag_busy()` / `blk_mq_tag_idle()`, which only perform work for shared-tag hardware queues.

## Dependencies
Includes public `linux/blk-mq.h` plus internal `blk-stat.h`. It depends on block core types such as `struct request_queue`, `struct blk_mq_hw_ctx`, `struct blk_mq_tags`, `struct blk_plug`, `struct bio`, and scheduler/debugfs types declared elsewhere.

## Integration points
Used by `blk-mq.c` and related blk-mq implementation files as the common internal contract. The sysfs declarations tie into `blk-sysfs.c`; tag APIs are consumed by allocation/dispatch code; and the context mapping helpers are central to drivers and schedulers that need to locate the correct hardware queue for a request.

## Risks
Because this is an internal header, stale assumptions about mapping, queue depth, or tag-sharing semantics can propagate widely. The inline helpers encode policy, such as treating `REQ_POLLED` as a poll queue and reads as `HCTX_TYPE_READ`, so changes here can subtly reroute traffic across the subsystem. Incorrect use of raw CPU-based context lookup can also be problematic in preemptible paths if callers assume strict CPU affinity rather than persistent queue contexts.

## Test/build signals
Build signals are strong because this header is included by core block code. Runtime signals come indirectly from successful request mapping, sysfs registration, tag allocation, and shared-tag busy/idle behavior. Breakage here would usually surface quickly as compile failures or widespread blk-mq regressions.

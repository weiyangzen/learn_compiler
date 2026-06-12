# Research: sources/linux/include/linux/blk-mq.h

## Purpose
`blk-mq.h` defines the block multi-queue request interface. It models requests, hardware contexts, tag sets, queue mapping, driver callbacks, request allocation, dispatch, completion, requeueing, freezing, polling, request payload iteration, and SG mapping.

## Important APIs/Data Structures
- `struct request`: the central in-flight I/O object containing queue pointers, operation flags, tags, sector/length cursors, bio chain, timing fields, segment counts, optional crypto state, scheduler/private fields, and completion callback.
- `struct blk_mq_hw_ctx`: per-hardware-queue dispatch state, CPU mask, scheduler data, tags, software contexts, wait state, kobject, and debugfs fields.
- `struct blk_mq_tag_set`: driver-owned shared tag configuration, queue maps, depth, flags, driver data, tag arrays, SRCU state, and update locks.
- `struct blk_mq_ops`: driver callbacks including `queue_rq`, `queue_rqs`, budget hooks, timeout, poll, completion, hctx/request init and teardown, cleanup, busy, and map_queues.
- Request APIs: `blk_mq_alloc_request()`, `blk_mq_free_request()`, `blk_mq_start_request()`, `blk_mq_end_request()`, `blk_mq_complete_request()`, `blk_update_request()`, `blk_abort_request()`.
- Queue/tag APIs: tag-set allocation/free, queue allocation/destroy, run/stop/quiesce/freeze/unfreeze helpers, queue mapping helpers, and tag iteration.
- Payload helpers: request bio iteration macros, `blk_rq_pos()`, `blk_rq_bytes()`, `blk_rq_cur_bytes()`, `blk_rq_sectors()`, `req_bvec()`, `blk_rq_map_sg()`.

## Control Flow
A driver defines `blk_mq_ops` and a `blk_mq_tag_set`, then allocates a queue or disk. The block layer allocates `struct request` objects from tags, maps bios into requests, dispatches them to `queue_rq()` or `queue_rqs()`, and transitions request state from idle to in-flight to complete. Completion can be direct, remote, softirq, or batched with `io_comp_batch` when no scheduler, error, or special end_io handler prevents batching. Freeze/quiesce helpers stop submission or dispatch while queue limits or topology change.

## Dependencies
This header includes `linux/blkdev.h`, `linux/sbitmap.h`, `linux/lockdep.h`, `linux/scatterlist.h`, `linux/prefetch.h`, `linux/srcu.h`, and `linux/rwsem.h`. It depends heavily on `blk_types.h` for `bio`, operations, flags, sectors, and status values.

## Integration Points
`blkdev.h` embeds mq state in `struct request_queue` and exposes queue limits and disk registration. `blk-mq-dma.h` maps requests for DMA, `blk-integrity.h` maps metadata payloads, `blktrace_api.h` traces requests, and drivers use `blk_mq_rq_to_pdu()` for private command storage after each request.

## Risks
Request state and tag lifetime are concurrency-sensitive: completing a request twice, freeing a tagged request too early, or racing queue freeze/quiesce can corrupt queues. Drivers must honor callback contracts, especially budget release and timeout handling. Helper comments warn that changes to `struct request` require updates in initialization code outside this header.

## Test/Build Signals
Build with block, debugfs, polling, schedulers, crypto, integrity, and timeout injection options. Runtime signals include clean request completion under stress, no tag leaks, correct CPU-to-hctx mapping, passing I/O scheduler tests, and no lockdep reports during freeze/quiesce/requeue paths.

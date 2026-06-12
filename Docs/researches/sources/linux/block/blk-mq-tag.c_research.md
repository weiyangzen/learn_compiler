# Research: sources/linux/block/blk-mq-tag.c

## Purpose
This file implements blk-mq tag allocation and tag iteration on top of scalable bitmaps. Tags identify in-flight requests within hardware queues and are the fundamental resource that limits dispatch concurrency.

## Important APIs/Data Structures
Important exported APIs include `blk_mq_get_tags()`, `blk_mq_get_tag()`, `blk_mq_put_tag()`, `blk_mq_put_tags()`, `blk_mq_all_tag_iter()`, `blk_mq_tagset_busy_iter()`, `blk_mq_tagset_wait_completed_request()`, `blk_mq_queue_tag_busy_iter()`, `blk_mq_init_tags()`, `blk_mq_free_tags()`, `blk_mq_tag_resize_shared_tags()`, `blk_mq_tag_update_sched_shared_tags()`, and `blk_mq_unique_tag()`. The main state is `struct blk_mq_tags`, which owns normal and reserved `sbitmap_queue`s, active-queue accounting, request-pointer arrays, and delayed-free page lists.

## Control Flow
Allocation starts in `blk_mq_get_tag()`, which chooses the reserved or normal bitmap, tries a fast allocation through `__blk_mq_get_tag()`, and if necessary runs the hardware queue and sleeps on an sbq wait state until a tag becomes available. If the request’s destination hctx changes while waiting, the code compensates by waking the previous wait queue to avoid starvation. Tag release clears the relevant bitmap bit through `blk_mq_put_tag()` or batched clear helpers. Separate iterator families walk active tags either queue-wide or tagset-wide, taking references to live requests when needed so callers can inspect started or completed requests safely enough. Initialization and teardown allocate or free the scalable bitmaps and defer final memory release through SRCU when request arrays were published.

## Dependencies
The file depends on scalable bitmaps, blk-mq context/hctx mapping, SRCU for safe tag-array replacement, request reference counting, and optional shared-tag fairness logic. It also uses scheduler helpers to update shallow depth for scheduler-owned tag maps indirectly via shared structures.

## Integration Points
Tag allocation is the heart of blk-mq dispatch, so this file is called by request allocation, dispatch throttling, timeout/drain logic, and debug or quiesce code that iterates busy requests. Shared-tag support ties it to tag sets spanning multiple queues, while scheduler tag resizing integrates it with elevator resource management.

## Risks
Waiting and remapping are the most subtle parts of the allocator. A sleeping allocation can wake on a different hctx than it slept on, and the code explicitly compensates to avoid wakeup loss or starvation. The iterator paths also walk live request tables that may briefly contain set bits without fully initialized requests, so they must tolerate `NULL` lookups and changing request state. Incorrect SRCU or deferred-free handling would be particularly dangerous because tag tables are shared across the hot I/O path.

## Test/Build Signals
Build signals are successful export of the tag APIs and clean linkage against sbitmap, SRCU, and blk-mq core helpers. Runtime signals include stable tag allocation/release under load, fairer wake-batch behavior for shared tags as active queue counts change, successful draining in `blk_mq_tagset_wait_completed_request()`, and meaningful unique tags that combine `queue_num` with per-hctx tag IDs.

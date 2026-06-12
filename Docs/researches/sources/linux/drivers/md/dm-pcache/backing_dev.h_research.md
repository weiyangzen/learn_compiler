# Research: sources/linux/drivers/md/dm-pcache/backing_dev.h

## Purpose
`backing_dev.h` defines the pcache backing-device I/O interface. It describes request objects, backing-device state, request construction options, and helper routines used by cache read/write, writeback, and metadata flows.

## Important APIs/Data Structures
`struct pcache_backing_dev_req` wraps a bio, request type, completion callback, list node, return code, and either upper-request clone metadata or kernel-memory bvec metadata. `struct pcache_backing_dev` stores the backing `dm_dev`, request/bvec mempools, submission and completion queues, work items, inflight tracking, and device size. `struct pcache_backing_dev_req_opts` is the construction contract for either `BACKING_DEV_REQ_TYPE_REQ` or `BACKING_DEV_REQ_TYPE_KMEM`. The inline `backing_dev_req_coalesced_max_len()` computes a contiguous safe length for vmalloc/device-page backed memory.

## Control Flow
Callers start the backing device, allocate or create a request with options, submit it directly or through the workqueue, and receive completion through the configured callback followed by automatic cleanup. Stop waits for all inflight requests and drains queued work.

## Dependencies
The header includes Device Mapper APIs and `pcache_internal.h`. It forward-declares `struct pcache_request` and `struct dm_pcache`, and depends on block bio types, mempools, workqueues, and page helpers through includers.

## Integration Points
`backing_dev.c` implements the declarations. `cache_req.c` uses request-type requests for cache misses. Other pcache components can use kernel-memory requests for writeback or metadata transfer to the backing device. The header connects backing I/O completion with pcache request refcounting.

## Risks
The request union requires callers to set `opts->type` and matching union fields correctly. The coalescing helper assumes vmalloc pages with the same device pgmap can be submitted together; callers must honor the returned length. Completion callbacks must not access freed request memory after `backing_dev_req_end()` continues cleanup.

## Test/Build Signals
Build validation includes all users agreeing on request option fields and callback signatures. Runtime validation includes both request types completing, inline versus pooled bvec allocation, inflight counter drain, and correct coalescing for vmalloc-backed persistent-memory buffers.

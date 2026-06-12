# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_queue.h

## Purpose
`rxe_queue.h` defines RXE's lock-free circular queue abstraction shared between driver, kernel ULPs, and userspace clients. It provides queue metadata plus inline producer/consumer helpers specialized by queue ownership.

## Important APIs/Data Structures
- `enum queue_type` distinguishes queues written/read by client, driver, or kernel ULP.
- `struct rxe_queue` stores the RXE device, shared buffer, mmap info, element sizing, index mask, queue type, and driver-private index copy.
- Inline helpers include `queue_empty()`, `queue_full()`, `queue_count()`, `queue_advance_producer()`, `queue_advance_consumer()`, `queue_head()`, and address/index conversion helpers.

## Control Flow
The queue is empty when producer and consumer indices match and full when advancing producer would equal consumer. Driver-owned indices are kept in `q->index` and mirrored to the shared buffer with release stores. Client-owned indices are loaded from the shared buffer with acquire loads when the driver reads them.

## Dependencies
It depends on `struct rxe_queue_buf` and `struct rxe_mmap_info` definitions supplied by RXE common headers, plus Linux memory barrier primitives.

## Integration Points
SQ, RQ, SRQ, and CQ implementations use these helpers for posting, consuming, polling, completion posting, and resizing. `rxe_verbs.c`, `rxe_req.c`, `rxe_resp.c`, and SRQ/CQ helpers all rely on the queue ownership model.

## Risks
Calling an advance helper with the wrong `queue_type` triggers warnings and can corrupt shared indices. Lock-free behavior assumes exactly one protected producer side and one protected consumer side. Userspace input is masked but still not trusted. Element sizing and index masks must remain powers of two.

## Test/Build Signals
Runtime tests should cover user and kernel posting paths, CQ polling, queue full/empty boundaries, memory ordering under concurrent access, and resize with active elements.

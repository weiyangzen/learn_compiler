# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_queue.c

## Purpose
`rxe_queue.c` implements allocation, mmap metadata, reset, resize, and cleanup for RXE circular queues used by SQs, RQs, SRQs, and CQs. It complements the inline producer/consumer operations in `rxe_queue.h`.

## Important APIs/Data Structures
- `do_mmap_info()` creates RXE mmap metadata, copies it to userspace, and links it onto the pending mmap list.
- `rxe_queue_init()` allocates a queue header and user-mappable buffer with rounded power-of-two element and slot sizes.
- `rxe_queue_resize()` allocates a new queue, publishes mmap info, locks producer/consumer sides, copies live entries, swaps queue headers, and frees the old buffer.
- `rxe_queue_cleanup()` releases mmap info or frees the vmalloc buffer.

## Control Flow
Queue creation rounds element size to at least a cache line and a power of two, adds one extra slot so full and empty states can be distinguished, and stores `index_mask` in both queue and shared buffer. Resize allocates a replacement queue, optionally prepares userspace mmap info, locks the relevant queue ends, copies active elements from consumer to producer order, swaps `struct rxe_queue` contents, then cleans up the temporary holder that now owns the old buffer.

## Dependencies
It depends on `vmalloc_user()`, RXE mmap helpers, pending mmap locking in `struct rxe_dev`, and queue inline helpers from `rxe_queue.h`.

## Integration Points
QP, SRQ, and CQ create paths allocate queues here. SRQ and CQ resize paths call `rxe_queue_resize()`. Userspace providers mmap buffers using metadata created by `do_mmap_info()`.

## Risks
Resize must preserve live elements and index ownership correctly. It requires callers to pass proper producer and consumer locks. Error paths around mmap metadata must free the newly allocated queue without losing the old one. Queue capacity is one less than slot count, which can be misread by callers.

## Test/Build Signals
Tests should create kernel and user queues, verify mmap info, fill and resize queues, reject shrink below live element count, reset queues, and validate cleanup through both mmap and non-mmap paths.

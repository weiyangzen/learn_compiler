# Research: sources/linux/net/xdp/xsk_queue.c

## Purpose

`xsk_queue.c` allocates and frees the shared ring memory used by AF_XDP RX, TX, fill, and completion queues.

## Important APIs/Data Structures

- `xskq_create()` allocates an `xsk_queue` and a user-mappable vmalloc ring.
- `xskq_destroy()` frees the ring and queue object.
- `xskq_get_ring_size()` computes the ring layout size for RX/TX descriptor rings or UMEM address rings.

## Control Flow

Creation allocates a zeroed queue, stores entry count and ring mask, computes the flexible-array ring size, page-aligns it, allocates zeroed user-mappable vmalloc memory with `vmalloc_user()`, stores the mmap size, and returns the queue. Destruction releases both vmalloc ring storage and queue metadata.

## Dependencies

The file depends on XSK ring structure definitions from `xsk_queue.h`, vmalloc, overflow-resistant structure sizing, and callers validating power-of-two entry counts before creation.

## Integration Points

`xsk.c` calls `xskq_create()` for socket and UMEM ring setsockopts, then exposes the ring through `mmap()`. Pool creation takes ownership of temporary fill/completion queues during bind.

## Risks

Ring sizing must avoid overflow before `PAGE_ALIGN()` and `vmalloc_user()`. The queue assumes `nentries` is a power of two so `ring_mask` works. Destroying queues still visible to user space or drivers would race, so ownership transfer and socket state checks in `xsk.c` are critical.

## Test/Build Signals

Tests should cover RX/TX and UMEM queue creation, invalid entry validation at the caller, mmap size limits, ring zero initialization, and cleanup on socket release and bind failures.

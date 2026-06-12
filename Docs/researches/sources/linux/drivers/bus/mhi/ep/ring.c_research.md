# Research: sources/linux/drivers/bus/mhi/ep/ring.c

## Purpose
Implements endpoint-side ring bookkeeping: converting host pointers to offsets, caching host ring contents, starting/resetting rings, adding event elements, and raising moderated interrupts.

## Important APIs/data structures
- `mhi_ep_ring_addr2offset()`: convert a host ring pointer into an element offset.
- `mhi_ep_update_wr_offset()`: refresh cached write position from the doorbell value.
- `mhi_ep_ring_add_element()`: write one new element into a host-visible ring and advance the read pointer.
- `mhi_ep_ring_init()`: populate ring metadata such as doorbell offsets and channel/event identifiers.
- `mhi_ep_ring_start()`: bind a ring to its host context, allocate a local cache, initialize offsets, and prefetch host-owned elements.
- `mhi_ep_ring_reset()`: cancel pending event-ring moderation work and free cached ring contents.
- Internal helpers `__mhi_ep_cache_ring()`, `mhi_ep_cache_ring()`, and delayed work `mhi_ep_raise_irq()`.

## Control flow
- Ring startup reads `rlen`, `rbase`, and initial `rp/wp` from the mapped host ring context.
- It allocates a local `ring_cache` and caches host-produced elements up to the current write pointer using the controller's synchronous read callback.
- `mhi_ep_update_wr_offset()` re-reads the host doorbell pointer and refreshes cached ring data.
- `mhi_ep_ring_add_element()` first updates the cached write pointer, computes free space, writes a new element into host memory with `write_sync()`, advances the local read offset, and writes the new `rp` back into the ring context.
- Event rings can defer interrupt delivery with `intmodt_work`; the delayed worker raises the IRQ and clears `irq_pending`.
- Reset frees the cache and stops any pending moderation work.

## Dependencies
- Endpoint controller callbacks `read_sync()`, `write_sync()`, and `raise_irq()`.
- MMIO doorbell helpers from `mmio.c`.
- Shared ring/context layouts from `common.h` and `internal.h`.

## Integration points
- `main.c` depends on this layer for command, channel, and event ring setup and movement.
- Event-delivery moderation logic couples directly to `mhi_ep_send_event()` in `main.c`.

## Risks
- Free-space calculation and offset management are correctness-critical; mistakes would corrupt host-visible ring state.
- Host memory is cached locally and refreshed incrementally, so stale or unexpected host writes can create subtle races.
- Only single-element insertion is supported for endpoint-produced event rings; batching is explicitly left as future work.

## Test/build signals
- Runtime validation is successful command/event/channel ring progression without `No space left in the ring` or `Failed to cache ring` errors.
- Build coverage is via endpoint object linkage.

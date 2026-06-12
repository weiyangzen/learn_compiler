# Research: sources/linux/net/xdp/xsk_queue.h

## Purpose

`xsk_queue.h` defines AF_XDP shared ring layouts and hot-path producer/consumer helpers for descriptor validation, reservation, submission, peeking, release, and statistics.

## Important APIs/Data Structures

- `struct xdp_ring`, `struct xdp_rxtx_ring`, and `struct xdp_umem_ring` define user/kernel shared ring memory.
- `struct xsk_queue` caches producer/consumer indexes and tracks invalid or empty descriptors.
- Descriptor validators include `xp_aligned_validate_desc()`, `xp_unaligned_validate_desc()`, and `xp_validate_desc()`.
- Consumer helpers include `xskq_cons_peek_desc()`, `xskq_cons_read_desc_batch()`, and release/cancel helpers.
- Producer helpers include `xskq_prod_reserve*()`, write helpers, and submit helpers.

## Control Flow

The ring model uses cached producer/consumer indexes and acquire/release barriers. Producers reserve slots, write descriptors or addresses, and submit by publishing the producer index. Consumers acquire the producer index, read and validate entries, then release by publishing the consumer index. TX descriptor validation rejects zero length, out-of-range addresses, metadata underflow, unsupported options, chunk overflow, and unaligned descriptors crossing non-contiguous pages.

## Dependencies

The header depends on AF_XDP UAPI descriptors, `struct xsk_buff_pool` geometry, unaligned address helpers from driver-facing XSK pool APIs, Linux memory-barrier primitives, and circular-buffer conventions.

## Integration Points

`xsk.c` uses these helpers for RX descriptor production and TX descriptor consumption. `xsk_buff_pool.c` consumes fill-ring addresses and completion rings. `xsk_diag.c` and getsockopt statistics read invalid and empty descriptor counters. `xsk_queue.c` allocates the rings defined here.

## Risks

Memory ordering is central: changing barriers can corrupt shared producer/consumer semantics on weakly ordered architectures. Descriptor validation must stay aligned with UMEM layout and metadata rules. Batched multi-buffer TX handling rewinds partial packets on invalid descriptors, which affects completion accounting.

## Test/Build Signals

Tests should cover producer/consumer wraparound, invalid descriptor counters, aligned and unaligned address validation, metadata option validation, multi-buffer continuation descriptors, completion ring backpressure, and mmap offset compatibility.

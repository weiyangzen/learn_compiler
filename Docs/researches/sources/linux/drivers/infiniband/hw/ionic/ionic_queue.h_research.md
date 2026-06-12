# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_queue.h

## Purpose
`ionic_queue.h` declares the Ionic RDMA ring-buffer abstraction and inline operations for queue occupancy, indexing, wrap color, element access, producer/consumer movement, and doorbell value construction.

## Important APIs/Data Structures
The central structure is `struct ionic_queue`, with `size`, `dma`, `ptr`, `prod`, `cons`, `mask`, `depth_log2`, `stride_log2`, and `dbell`. Non-inline APIs are `ionic_queue_init()` and `ionic_queue_destroy()`. Inline APIs include `ionic_queue_empty()`, `ionic_queue_length()`, `ionic_queue_length_remaining()`, `ionic_queue_full()`, `ionic_color_wrap()`, `ionic_queue_at()`, `ionic_queue_at_prod()`, `ionic_queue_at_cons()`, `ionic_queue_next()`, `ionic_queue_produce()`, `ionic_queue_consume()`, `ionic_queue_consume_entries()`, `ionic_queue_dbell_init()`, and `ionic_queue_dbell_val()`.

## Control Flow
The header's inline helpers assume a power-of-two ring with one reserved entry. Producers write at `prod`, then call `ionic_queue_produce()`. Consumers read at `cons`, then call `ionic_queue_consume()` or advance several entries. Occupancy is `(prod - cons) & mask`; full is `length == mask`. Doorbell values combine precomputed queue-id bits with the producer index. CQ color wrap toggles when an index wraps to zero.

## Dependencies
The header depends on `<linux/io.h>` and `ionic_regs.h` for doorbell encoding, plus kernel integer/bit types through included headers. It assumes pointer arithmetic on `void *`, which is accepted in the kernel's GNU C environment.

## Integration Points
`ionic_queue.c` initializes the fields used here. `ionic_datapath.c` uses the helpers extensively for SQ/RQ/CQ posting and polling. Admin and event queue code use the same abstraction for command/event rings. Doorbell construction integrates with `ionic_dbell_ring()` and qtype-specific doorbell pages from `ionic_lif_cfg`.

## Risks
The helpers do not perform bounds checks beyond arithmetic masking; callers must not produce into full queues or consume empty queues. The "to-device only" notes matter for length/empty semantics because device-owned queues may use different producer ownership. Incorrect `stride_log2` or `mask` initialization corrupts element addressing. CQ color handling must be coordinated with CQE cleanup and hardware ownership.

## Test/Build Signals
Unit-like validation can exercise wrap, full, empty, length, and doorbell encoding for small depths. Runtime signals include no out-of-bounds queue access warnings, correct CQ color behavior after wrap, and device doorbells observing the expected producer index.

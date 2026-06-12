# Research: sources/linux/include/linux/blk-integrity.h

## Purpose
`blk-integrity.h` exposes block-layer protection information and metadata-integrity helpers. It connects queue integrity limits, bio integrity payloads, request scatter-gather mapping, DMA iteration, and ioctl capability reporting.

## Important APIs/Data Structures
- Flags: `enum blk_integrity_flags` includes no-verify, no-generate, device-capable, ref-tag, stacked, and split-interval capability bits.
- Profile/limit helpers: `blk_integrity_profile_name()`, `queue_limits_stack_integrity()`, `queue_limits_stack_integrity_bdev()`, `blk_get_integrity()`, `bdev_get_integrity()`, `blk_integrity_queue_supports_integrity()`.
- Request mapping: `blk_rq_map_integrity_sg()`, `blk_rq_count_integrity_sg()`, `blk_rq_integrity_map_user()`.
- DMA iteration: `blk_rq_integrity_dma_map_iter_start()` and `blk_rq_integrity_dma_map_iter_next()`.
- Size helpers: `queue_max_integrity_segments()`, `bio_integrity_intervals()`, `bio_integrity_bytes()`, `blk_integrity_rq()`, `rq_integrity_vec()`.
- Bio action API: `enum bio_integrity_action`, `__bio_integrity_action()`, and `bio_integrity_action()`.

## Control Flow
If `CONFIG_BLK_DEV_INTEGRITY` is enabled, request and bio helpers query `queue_limits.integrity`, map integrity payloads into scatterlists or DMA ranges, and compute metadata sizes from sector counts and interval exponent. If disabled, stubs return unsupported errors, zero counts, false predicates, or empty vectors. `bio_integrity_action()` short-circuits when the target disk has no integrity profile or the bio already has an integrity payload.

## Dependencies
It includes `linux/blk-mq.h`, `linux/bio-integrity.h`, and `linux/blk-mq-dma.h`. It depends on `struct request`, `struct request_queue`, `struct block_device`, `struct blk_integrity`, `struct bio_integrity_payload`, scatterlists, and DMA IOVA state.

## Integration Points
`blkdev.h` defines `struct blk_integrity` inside queue limits and exports max integrity I/O sizing. `blk_types.h` embeds `bi_integrity` in `struct bio` under `CONFIG_BLK_DEV_INTEGRITY`, and `blk-mq.h` tracks `nr_integrity_segments` in each request.

## Risks
The interval calculation assumes integrity interval exponent relative to 512-byte sectors; wrong values can under- or over-size metadata. Stacked queues must merge integrity limits conservatively. Mapping user metadata has error and lifetime risks, and disabled-config stubs require callers to handle unsupported integrity cleanly.

## Test/Build Signals
Build with and without `CONFIG_BLK_DEV_INTEGRITY`. Runtime validation should include DIF/DIX-capable devices or emulation, request SG mapping counts, metadata ioctl behavior, and bio splitting at integrity interval boundaries.

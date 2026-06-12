# Research: sources/linux/drivers/net/ethernet/sfc/siena/rx_common.c

## Purpose
`rx_common.c` provides shared RX queue infrastructure: page allocation/recycling, queue probe/init/fini/remove, descriptor refill, slow-fill scheduling, GRO page delivery, RSS indirection defaults, filter spec helpers, and optional accelerated RFS filter management.

## Important APIs/Data Structures
- RX queue lifecycle: `efx_siena_probe_rx_queue()`, `efx_siena_init_rx_queue()`, `efx_siena_fini_rx_queue()`, and `efx_siena_remove_rx_queue()`.
- Buffer/page handling: `efx_siena_recycle_rx_pages()`, `efx_siena_discard_rx_packet()`, `efx_siena_free_rx_buffers()`, `efx_init_rx_buffers()`, and `efx_unmap_rx_buffer()`.
- Refill: `efx_siena_fast_push_rx_descriptors()` and `efx_siena_rx_slow_fill()`.
- GRO: `efx_siena_rx_packet_gro()`.
- RSS/filter helpers: `efx_siena_set_default_rx_indir_table()`, `efx_siena_filter_is_mc_recipient()`, `efx_siena_filter_spec_equal()`, and `efx_siena_filter_spec_hash()`.
- Optional RFS: hash add/find/delete, async insertion worker, `efx_siena_filter_rfs()`, and `__efx_siena_filter_rfs_expire()`.

## Control Flow
Probe allocates a power-of-two software RX buffer ring and delegates hardware queue allocation to `efx_nic_probe_rx()`. Init resets producer/consumer counters, creates a recycle ring, computes `max_fill` and `fast_fill_trigger`, registers XDP RX queue info, and initializes the hardware queue.

Fast refill checks fill level against the trigger, allocates/reuses pages in batches, maps pages for DMA, carves each page into RX buffers with XDP headroom and IP alignment, marks the last buffer in each page, and notifies hardware if descriptors were added. Allocation failure schedules a slow-fill timer, which later posts a fill event to NAPI.

Completion-time recycle only places pages in the recycle ring after the final buffer in a page is processed. If the page still has external references or the recycle ring is full, DMA is unmapped and the page is released.

RFS insertion reserves an in-flight slot, dissects the SKB flow, builds an RX filter spec, records/updates an ARFS rule under a hash lock, and schedules work to call the NIC type's filter insert hook. Expiry scans per-channel filter IDs under `rps_mutex`.

## Dependencies
- Includes Linux module, IOMMU, and RPS headers.
- Depends on local `net_driver.h`, `efx.h`, `nic.h`, and `rx_common.h`.
- Uses NIC type hooks for RX queue operations, filter table operations, and RFS expiry.
- Uses Linux XDP RX queue registration and GRO APIs.
- Uses jhash, flow dissector, RFS, SKB, and netdev reference tracking APIs under `CONFIG_RFS_ACCEL`.

## Integration Points
- `rx.c` uses buffer free/recycle and GRO helpers.
- Queue setup/teardown code uses the lifecycle functions.
- NIC-specific RX event code relies on descriptor refill and hardware notification.
- Filter setup/removal is coordinated with MAC lock and filter semaphore.
- RFS integrates with the kernel's `ndo_rx_flow_steer`-style flow steering and hardware filter tables.

## Risks
- Page recycling requires precise ownership: recycling before the last buffer in a page would allow a page to be in hardware and the recycle ring simultaneously.
- Refill assumes caller serialization, normally NAPI or disabled NAPI.
- XDP RX queue registration failure is recorded but hardware RX queue init still proceeds.
- RFS async insertion has multiple IDs and states; races are controlled by locks but stale rules and failed insertions require careful expiry.
- `efx_siena_filter_spec_equal()` compares a tail range of `struct efx_filter_spec`, so layout changes can affect equality/hash behavior.

## Test/Build Signals
- Build validates optional `CONFIG_RFS_ACCEL` paths and XDP APIs.
- Runtime signals include RX queue probe/init/fini/remove without leaks, descriptor rings staying filled, slow-fill counter only rising under pressure, page recycle counters behaving plausibly, GRO delivery, RSS indirection defaults, filter table probe/remove, and RFS insertion/expiry logs/counters.

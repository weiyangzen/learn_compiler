# Research: sources/linux/drivers/net/ethernet/sfc/rx_common.c

## Purpose
This file implements common RX queue infrastructure for SFC devices: page recycling, RX buffer allocation and DMA mapping, descriptor refill, GRO fragment delivery, RSS indirection defaults, filter-spec equality/hash helpers, optional accelerated RFS management, and filter table probe/remove glue.

## Important APIs/Data Structures
- Page recycling uses `struct efx_rx_page_state` stored at the start of each page and `rx_queue->page_ring` with add/remove counters.
- Queue lifecycle APIs include `efx_probe_rx_queue()`, `efx_init_rx_queue()`, `efx_fini_rx_queue()`, and `efx_remove_rx_queue()`.
- Buffer APIs include `efx_unmap_rx_buffer()`, `efx_free_rx_buffers()`, `efx_rx_config_page_split()`, and `efx_fast_push_rx_descriptors()`.
- Packet delivery support includes `efx_rx_packet_gro()`.
- RSS/filter helpers include `efx_find_rss_context_entry()`, `efx_set_default_rx_indir_table()`, `efx_filter_is_mc_recipient()`, `efx_filter_spec_equal()`, and `efx_filter_spec_hash()`.
- Under `CONFIG_RFS_ACCEL`, RFS helpers manage `struct efx_arfs_rule`, async insertion slots, and expiry.

## Control Flow
Queue probe allocates the software RX buffer ring and delegates hardware ring allocation to `efx_nic_probe_rx()`. Queue init resets counters, sets up the page recycle ring, calculates refill thresholds, registers XDP RX queue info, and initializes the hardware RX queue. Finalization stops slow-fill timers/work, releases outstanding buffers, drains the recycle ring, and unregisters XDP queue info; removal delegates hardware cleanup and frees the software ring.

Descriptor refill computes current fill level, allocates batches of pages, maps them for DMA, splits pages into RX buffers with XDP headroom and alignment, marks the last buffer in each page, and notifies hardware if new descriptors were added. Allocation failure schedules a slow-fill timer that posts a refill event later. GRO delivery builds frag-only NAPI SKBs and records hash/checksum/RX queue metadata.

Filter probing calls the NIC-type filter table probe under `mac_lock`, then optionally allocates per-channel RFS flow arrays. RFS insertion dissects skb flow keys, builds a filter spec, tracks or creates a hash-table rule, queues async filter insertion work, and later records filter IDs for expiry. Expiry walks per-channel filter IDs with a quota under `rps_mutex`.

## Dependencies
The file depends on page allocation, DMA mapping, timers, workqueues, NAPI/GRO, XDP RX queue registration, RSS ethtool contexts, Jenkins hash, RPS/RFS APIs, SFC filter APIs, and NIC-type callbacks for RX rings and filter tables.

## Integration Points
`rx.c` uses buffer free/recycle and GRO helpers. Hardware-specific RX ring code is called through `nic_common.h` wrappers. Ettool RSS operations use the RSS helpers. Filter table setup/removal is part of device probe/teardown. Accelerated RFS hooks integrate with the network stack through `efx_filter_rfs()` when enabled.

## Risks
Page recycling depends on reference counts and only recycling the final buffer in a page; mistakes can leave pages DMA-mapped while visible in two places. Refill assumes caller serialization via NAPI or disabled NAPI. Slow-fill is a recovery path for atomic allocation failures and must be cancelled during queue shutdown. RFS async insertion must handle reused rules, failure markers, and filter expiry races.

## Test/Build Signals
Build with and without `CONFIG_RFS_ACCEL` is important. Runtime signals include RX queue probe/init/fini/remove, descriptor refill under memory pressure, page recycle hit/fail/full counters, XDP queue registration, GRO RX, RSS default table setup, multicast filter recognition, filter table probe/remove, RFS insertion/expiry, and timer/work cancellation during device stop.

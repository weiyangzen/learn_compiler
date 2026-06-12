# Research: sources/linux/drivers/net/ethernet/sfc/falcon/rx.c

## Purpose
Implements the Falcon driver's RX data path: RX buffer allocation, DMA mapping and syncing, page recycling, descriptor refill, packet completion handling, SKB/GRO delivery, RX queue lifecycle, RFS filter steering helpers, and multicast-recipient filter classification.

## Important APIs/data structures
- `ef4_rx_config_page_split()` derives per-page RX layout fields on `struct ef4_nic`: buffer step, buffers per page, truesize, and pages per refill batch.
- `ef4_fast_push_rx_descriptors()` is the hot refill path. It allocates batches with `ef4_init_rx_buffers()` and notifies hardware via `ef4_nic_notify_rx_desc()`.
- `ef4_rx_packet()` is the first half of RX completion processing. It validates fragment count and length, syncs DMA buffers, recycles pages, and pipelines the packet for later delivery.
- `__ef4_rx_packet()` is the second half. It reads prefix length if required, handles loopback self-test delivery, applies RX checksum policy, and chooses GRO or normal SKB delivery.
- `ef4_probe_rx_queue()`, `ef4_init_rx_queue()`, `ef4_fini_rx_queue()`, and `ef4_remove_rx_queue()` manage software rings, hardware rings, timers, and recycle storage.
- `ef4_filter_rfs()`, `__ef4_filter_rfs_expire()`, and `ef4_filter_is_mc_recipient()` support accelerated receive-flow steering and filter classification.

## Control flow
RX queue setup allocates a power-of-two software ring and asks NIC-specific code to allocate the hardware ring. Initialization then creates the page recycle ring, resets queue counters, calculates `max_fill` and `fast_fill_trigger`, enables refill, and initializes NIC RX descriptors.

Refill starts when the queue fill level drops below the trigger. `ef4_init_rx_buffers()` either reuses a page from the recycle ring or allocates and DMA-maps a new page, then divides it into one or more `ef4_rx_buffer` entries. Each buffer gets a DMA address adjusted by `rx_ip_align`, while the last buffer for a page is marked `EF4_RX_BUF_LAST_IN_PAGE`.

On RX completion, `ef4_rx_packet()` records packet metadata in the first buffer, validates multi-fragment consistency, discards invalid packets, DMA-syncs the first and tail fragments, removes the prefix from the visible data, recycles pages, flushes any previously pipelined packet, and stores the new packet index/count on the channel. `__ef4_rx_packet()` later touches payload, optionally feeds loopback self-test, or builds an SKB. TCP packets go through `napi_get_frags()`/`napi_gro_frags()` when possible; other packets use `ef4_rx_mk_skb()` and `netif_receive_skb()`.

Queue teardown deletes the slow-fill timer, finalizes every outstanding buffer from `removed_count` to `added_count`, unmaps/free pages in the recycle ring, removes the hardware ring, and frees software memory.

## Dependencies
- Linux networking and DMA APIs: SKB allocation, GRO, NAPI, flow dissector, DMA map/sync/unmap, page refcounts, RFS/RPS identifiers.
- Falcon driver internals from `net_driver.h`, `efx.h`, `nic.h`, `selftest.h`, `workarounds.h`, and `filter.h`.
- NIC-type callbacks such as `ef4_nic_probe_rx()`, `ef4_nic_init_rx()`, `ef4_nic_notify_rx_desc()`, `ef4_nic_generate_fill_event()`, `filter_rfs_insert`, and `filter_rfs_expire_one`.
- Hardware workaround macros, especially `EF4_WORKAROUND_8071()` for overlength RX recovery behavior.

## Integration points
- The event/NAPI path calls `ef4_rx_packet()` and `__ef4_rx_packet()` as split packet processing stages.
- The self-test code receives loopback packets through `ef4_loopback_rx_packet()` when `efx->loopback_selftest` is set.
- RFS code builds `struct ef4_filter_spec` and delegates insertion/expiration to NIC-type filter operations.
- Network stack integration occurs through GRO, `netif_receive_skb()`, RX hash assignment, checksum flags, and RX queue recording.

## Risks
- Page recycling relies on exact page refcount and `EF4_RX_BUF_LAST_IN_PAGE` accounting; a missed page reference, stale ring slot, or premature reuse can corrupt DMA ownership.
- Multi-fragment length validation is critical because the code later adjusts only the final fragment length and assumes in-order consumption.
- Overlength packets may trigger reset recovery or intentional leakage on older Falcon hardware, so behavior varies by revision.
- `ef4_rx_packet_gro()` and `ef4_rx_mk_skb()` transfer page ownership by clearing `rx_buf->page`; error paths must free exactly the buffers still owned by the driver.
- RFS expiration is protected by `filter_lock` and cursor state; missed cursor updates can leak steering filters.

## Test/build signals
- Builds depend on kernel config paths such as `CONFIG_RFS_ACCEL`, `CONFIG_PPC64`, `CONFIG_IOMMU`, and efficient unaligned access.
- RX self-test signal comes indirectly through loopback packets consumed by `selftest.c`.
- Runtime diagnostics include RX overlength counters, `n_rx_noskb_drops`, recycle counters, slow-fill count, RFS add/expire logs, and NIC reset scheduling.
- Compile-time safety uses `EF4_BUG_ON_PARANOID()`, `WARN_ON()`, and feature-dependent branches for GRO/checksum/hash behavior.

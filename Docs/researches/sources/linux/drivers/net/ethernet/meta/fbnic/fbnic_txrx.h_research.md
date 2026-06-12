# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_txrx.h

## Purpose

This header defines FBNIC queue, descriptor, ring, NAPI, XDP, and queue-stat data structures and constants. It also declares the TX/RX datapath, resource lifecycle, NAPI, queue management, debug, interrupt, and queue idle APIs implemented by `fbnic_txrx.c`.

## Important APIs/Data Structures

- Queue sizing constants define minimum descriptor counts, maximum TX/RX/XDP queues, ring size bounds, defaults, coalescing defaults, and header split thresholds.
- `struct fbnic_queue_stats` stores generic packet/byte/drop counters plus TX, RX, or BDQ-specific counters protected by `u64_stats_sync`.
- `struct fbnic_ring` represents a hardware ring and overlays buffer-context pointers for RCQ, BDQ, TWQ, and generic use.
- `struct fbnic_q_triad` groups two subqueues and one completion queue, plus XDP RX queue metadata.
- `struct fbnic_napi_vector` stores NAPI state, device pointers, debug state, vector index, triad counts, and a flexible array of queue triads.
- Prototypes expose TX, features check, stats aggregation, resource allocation, queue enable/disable, NAPI handling, drop-mode configuration, fill/flush, idle wait, and debug hooks.

## Control Flow

The header describes the queue model consumed by netdev and PCI code. Netdev open allocates NAPI vectors and resources, then PCI/netdev up paths enable and fill queues. Interrupts schedule NAPI, which cleans TX/RX completion queues. Stop paths disable NAPI and queues, wait for idle, flush buffers, aggregate stats, and free resources.

## Dependencies

It includes Linux netdevice, skb, type, u64 stats, and XDP headers. It forward-declares `struct fbnic_net` and exports `fbnic_queue_mgmt_ops` for netdev queue memory management.

## Integration Points

- `fbnic_netdev.h` embeds ring pointer arrays and queue stats defined here.
- `fbnic_netdev.c` installs `fbnic_xmit_frame()`, `fbnic_features_check()`, and `fbnic_queue_mgmt_ops`.
- `fbnic_pci.c` uses up/down/enable/disable/fill/flush/idle/depletion helpers.
- `fbnic_phylink.c` calls `fbnic_config_drop_mode()` after pause negotiation.

## Risks

- Ring flags carry multiple meanings: disabled, context-backed, and stats-backed. Misinterpreting them can allocate wrong buffers or aggregate invalid counters.
- Descriptor-space constants are coupled to hardware descriptor formats and SKB fragmentation limits.
- Queue maxima and array sizes must match netdev-private arrays and hardware queue counts.
- The flexible array in `struct fbnic_napi_vector` requires allocation sizes to match the TX/RX triad count exactly.

## Test/Build Signals

- Compile coverage should catch API drift between declarations and `fbnic_txrx.c`.
- Runtime tests should validate minimum/default queue sizes, XDP queue mapping, stats aggregation after open/stop, queue idle waits, and per-queue NAPI association.
- Static review should confirm new stats fields are mirrored in aggregation functions and `BUILD_BUG_ON` checks in the implementation.

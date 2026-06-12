# Research: sources/linux/drivers/net/ethernet/sfc/tx_common.c

## Purpose
This file provides shared TX queue lifecycle, descriptor buffer cleanup, DMA mapping, completion handling, queue unwind, descriptor-count estimation, and software TSO fallback helpers for the SFC driver.

## Important APIs/Data Structures
Public functions include `efx_probe_tx_queue()`, `efx_init_tx_queue()`, `efx_fini_tx_queue()`, `efx_remove_tx_queue()`, `efx_dequeue_buffer()`, `efx_xmit_done_check_empty()`, `efx_xmit_done()`, `efx_enqueue_unwind()`, `efx_tx_map_chunk()`, `efx_tx_tso_header_length()`, `efx_tx_map_data()`, `efx_tx_max_skb_descs()`, and `efx_tx_tso_fallback()`. It manipulates `struct efx_tx_queue`, `struct efx_tx_buffer`, SKB fragments, DMA mappings, and netdev TX queues.

## Control Flow
Probe allocates the software ring, copybreak page array, hardware TX ring, and registers the queue by type on its channel. Init resets counters and hardware descriptor state. Fini drains outstanding buffers and resets the core queue. Remove tears down hardware state and frees copybreak pages and software rings. Completion walks descriptors up to a hardware index, dequeues DMA/SKB/XDP resources, updates stats, wakes the netdev queue if fill level is below threshold, and records empty state. Mapping creates one or more descriptors per DMA region, with final descriptors owning DMA unmap and SKB completion state.

## Dependencies
It depends on `net_driver.h`, `efx.h`, `nic_common.h`, `tx_common.h`, and `<net/gso.h>`. It calls NIC hooks such as `efx_nic_probe_tx()`, `efx_nic_init_tx()`, `efx_nic_remove_tx()`, and optional `tx_limit_len`.

## Integration Points
`tx.c` uses these helpers for normal SKB and XDP descriptor management. `tx_tso.c` follows the same buffer ownership conventions. The netdev queue state is coordinated with Linux networking through `netif_tx_wake_queue()` and `netdev_tx_reset_queue()`.

## Risks
Descriptor ownership is subtle: the final buffer for an SKB or fragment owns the unmap length and completion marker. Spurious completions schedule `RESET_TYPE_TX_SKIP`. `efx_tx_tso_fallback()` recursively enqueues software-segmented SKBs and assumes feature filtering rejected truly unsupported packets before this point.

## Test/Build Signals
Build signals include DMA mapping helpers, SKB fragment APIs, and NIC TX operations. Runtime signals include queue creation/removal logs, merge event counters, queue wakeups, reset scheduling on invalid completions, and correct freeing of SKB/XDP frames under TX completion and teardown.

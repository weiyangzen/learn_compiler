# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_tx.c

## Purpose
This file implements PF transmit queue allocation, cleanup, and completion handling for Octeon input queues. It owns coherent descriptor/SGL memory, per-descriptor SKB tracking, DMA unmapping on completion, queue wakeups, and shutdown cleanup.

## Important APIs/Data Structures
Public APIs are `octep_setup_iqs()`, `octep_free_iqs()`, `octep_clean_iqs()`, and `octep_iq_process_completions()`. Internal helpers include `octep_iq_reset_indices()`, `octep_iq_free_pending()`, `octep_setup_iq()`, and `octep_free_iq()`. Important structures are `struct octep_iq`, `struct octep_tx_buffer`, `struct octep_tx_desc_hw`, and `struct octep_tx_sglist_desc`.

## Control Flow
Setup creates one IQ per active IO ring, allocates the descriptor ring, allocates coherent SGL storage for all descriptors, allocates buffer tracking, assigns each descriptor a private SGL slice, resets indices, and calls chip ops to program queue registers. Completion polling asks chip ops for the hardware read index, walks descriptors from `flush_index`, unmaps either a single DMA buffer or all SGL entries, frees SKBs, updates stats, completes the netdev TX queue, and wakes stopped subqueues when ring space recovers.

## Dependencies
The file depends on Linux DMA coherent allocation, DMA unmap APIs, SKB fragment helpers, vmalloc/vfree, and netdev TX queue accounting. It uses config accessors and hardware callbacks from `octep_main.h`.

## Integration Points
`octep_start_xmit()` in `octep_main.c` fills descriptors and buffer tracking consumed here. `octep_napi_poll()` calls `octep_iq_process_completions()` with the NAPI budget. Chip-specific code supplies `update_iq_read_idx()` and IQ register pointers. Stats feed netdev and ethtool reporting.

## Risks
DMA unmap lengths and SGL lane ordering must match transmit mapping in `octep_start_xmit()`. Completion processing assumes `tx_buffer->skb` is valid for every descriptor between `flush_index` and hardware read index. Queue index arithmetic relies on ring sizes configured as powers of two. Allocation unwind must free coherent rings in reverse order without leaking partial queues.

## Test/Build Signals
Build signals include TX descriptor size agreement with the header and successful compilation with main. Runtime signals include TX packets completing, netdev TX queues waking after pressure, no DMA API warnings, accurate bytes/packet stats, and clean shutdown with pending SKBs freed.

# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_tx.c

## Purpose
Implements transmit queue allocation, completion processing, pending-buffer cleanup, and TX queue teardown for the Octeon EP VF driver.

## Important APIs/Data Structures
- Public entry points: `octep_vf_iq_process_completions()`, `octep_vf_clean_iqs()`, `octep_vf_setup_iqs()`, and `octep_vf_free_iqs()`.
- Internal helpers: `octep_vf_iq_reset_indices()`, `octep_vf_iq_free_pending()`, `octep_vf_setup_iq()`, and `octep_vf_free_iq()`.
- Uses `struct octep_vf_iq`, `struct octep_vf_tx_buffer`, `struct octep_vf_tx_sglist_desc`, and `struct octep_vf_iq_stats`.
- Uses hardware operation callbacks `setup_iq_regs()` and `update_iq_read_idx()`.

## Control Flow
Queue setup allocates an input queue object, a coherent 64-byte descriptor ring, coherent per-descriptor SGLIST memory, and a virtual buffer-info array. It precomputes each buffer-info entry's SGLIST CPU and DMA address, resets indices, invokes chip-specific register setup, and increments `num_iqs`.

Completion processing asks hardware for the current read index, walks descriptors from `flush_index` to that read index subject to budget, unmaps linear or scatter/gather DMA mappings, frees SKBs, updates statistics, advances `flush_index`, and wakes stopped netdev subqueues when descriptor space is available.

Cleanup during shutdown walks pending descriptors from `flush_index` to `host_write_index`, unmaps/freeing SKBs even if hardware did not report completion, then resets the netdev TX queue. Freeing releases buffer info, descriptor ring, SGLIST memory, and queue objects.

## Dependencies
Uses Linux DMA APIs, SKB shared-info/fragments, netdev queue helpers from `net/netdev_queues.h`, coherent DMA allocation, vmalloc, and driver configuration macros for ring size and doorbell thresholds.

## Integration Points
Transmit preparation code elsewhere fills `iq->desc_ring` and `iq->buff_info`; this file owns lifecycle and completion reclamation. Queue wake integrates with Linux networking via `netif_subqueue_completed_wake()`. Hardware-specific register programming and read-index updates are abstracted through `oct->hw_ops`.

## Risks
- Scatter/gather unmap length indexing differs between completion and pending-cleanup paths; any mismatch can create DMA API bugs.
- `octep_vf_free_iqs()` assumes queue pointers exist for configured rings.
- Completion progress depends on accurate hardware read-index updates; stale indices can hold SKBs and stop queues.
- Budget-limited completion returns `!budget`, so callers must interpret saturation correctly.

## Test/Build Signals
Useful signals are successful driver compilation, TX queue setup under probe, linear and fragmented packet TX, queue stop/wake behavior under pressure, no DMA API warnings, and correct cleanup during interface down or driver unload.

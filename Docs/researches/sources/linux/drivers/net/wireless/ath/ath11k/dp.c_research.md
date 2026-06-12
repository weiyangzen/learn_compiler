# Research: sources/linux/drivers/net/wireless/ath/ath11k/dp.c

## Purpose

`dp.c` implements shared ath11k datapath setup, teardown, and interrupt servicing. It allocates and configures HAL SRNG rings, WBM link descriptors, TX completion resources, per-PDEV RX/monitor resources, HTT service connection state, peer datapath routing and RX TID setup, vdev TX metadata, and optional shadow-register timers. It is the central glue between core device state, HAL ring primitives, WMI peer configuration, HTC/HTT transport, and TX/RX datapath modules.

## Important APIs And Data Structures

- Peer lifecycle: `ath11k_dp_peer_setup()` configures default REO routing and RX TID/fragment state; `ath11k_dp_peer_cleanup()` removes RX TID state and clears `peer->dp_setup_done`.
- Ring lifecycle: `ath11k_dp_srng_setup()` allocates aligned DMA memory, sets MSI/interrupt thresholds, calls `ath11k_hal_srng_setup()`, and records ring IDs; `ath11k_dp_srng_cleanup()` frees coherent or noncoherent ring memory.
- Common datapath lifecycle: `ath11k_dp_alloc()` initializes SOC-level datapath state, WBM idle ring, link descriptors, common SRNGs, TX ring IDRs/status buffers, and DSCP/TID mapping. `ath11k_dp_free()` releases the same resources and pending TX SKBs.
- PDEV lifecycle: `ath11k_dp_pdev_pre_alloc()`, `ath11k_dp_pdev_alloc()`, and `ath11k_dp_pdev_free()` initialize and release per-radio RX and monitor resources.
- Interrupt servicing: `ath11k_dp_service_srng()` dispatches an external IRQ group to TX completion, RX error, WBM error, REO destination RX, monitor status, REO status, RXDMA error, and RXDMA refill handlers.
- Link descriptors: `ath11k_dp_link_desc_setup()`, `ath11k_dp_link_desc_cleanup()`, and helpers allocate descriptor banks and optionally create a scatter idle list when descriptor memory exceeds the threshold.
- HTT connection: `ath11k_dp_htt_connect()` connects the datapath HTT HTC service and stores the endpoint ID.
- VDEV TX attachment: `ath11k_dp_vdev_tx_attach()` fills HTT TCL metadata and address-search flags for STA/AP/IBSS modes.
- Shadow timer API: `ath11k_dp_shadow_init_timer()`, `ath11k_dp_shadow_start_timer()`, `ath11k_dp_shadow_stop_timer()`, and `ath11k_dp_stop_shadow_timers()` defer HP/TP shadow updates on hardware that supports shadow registers.

## Control Flow

- Peer setup first sends `WMI_PEER_SET_DEFAULT_ROUTING` using the radio MAC ID converted to a REO destination ring. It then sets up RX TID queues for all QoS TIDs plus the non-QoS TID and creates RX fragment context. Failure unwinds already-created TIDs under `ab->base_lock`.
- SRNG setup obtains entry size and maximum entries from HAL, caps requested entries, allocates DMA memory, aligns base addresses, configures MSI group data from hardware ring masks, assigns interrupt thresholds by ring type, marks cacheable rings when hardware parameters allow it, and finally asks HAL to instantiate the ring.
- Common SRNG setup creates WBM release, TCL command/status, per-TX TCL data/completion, REO reinject, RX release, REO exception, REO command/status rings, initializes HAL TX/REO command rings, starts shadow timers, and invokes hardware-specific REO setup. Any error calls common cleanup.
- Link descriptor setup calculates the number of banks from total descriptor memory, allocates aligned banks, and either programs descriptors directly into an SRNG under its lock or sets up a HAL scatter idle list for large allocations.
- `ath11k_dp_service_srng()` consumes the NAPI budget in priority order: TX completions, RX errors, RX WBM errors, REO RX, monitor rings, REO status, RXDMA errors, and RXDMA refill. It stops when the budget is exhausted and returns total work done.
- Full allocation starts with WBM idle ring and descriptors, then common SRNGs, then per-TX-ring software state. Failure paths unwind common rings and link descriptors.
- Freeing reverses allocation: link descriptors and WBM idle ring, common rings, REO command lists, pending TX SKBs from each ring IDR, TX IDRs, and TX status buffers.
- Shadow timer handler checks whether TX activity changed during the interval. If yes it re-arms; otherwise it marks the timer stopped and updates HAL shadow HP/TP.

## Dependencies

- Includes `core.h`, `dp_tx.h`, `hal_tx.h`, `hif.h`, `debug.h`, `dp_rx.h`, and `peer.h`.
- Uses HAL SRNG APIs, HAL TX/REO initialization helpers, HAL link descriptor setup, and hardware parameter callbacks.
- Uses WMI for peer routing configuration and HTC for HTT service connection.
- Uses datapath TX/RX modules for completion, RX processing, RX error handling, monitor processing, RX buffer replenishment, and REO status.
- Uses kernel DMA allocation APIs, IDR, timers, spinlocks, NAPI budget conventions, wait queues, atomics, and exported symbol support.

## Integration Points

- Device bring-up calls `ath11k_dp_alloc()`, `ath11k_dp_pdev_pre_alloc()`, `ath11k_dp_pdev_alloc()`, and `ath11k_dp_htt_connect()` as part of datapath initialization.
- Device shutdown/error paths call `ath11k_dp_pdev_free()` and `ath11k_dp_free()` to release rings, descriptors, pending TX buffers, and monitor resources.
- IRQ/NAPI code calls `ath11k_dp_service_srng()` for external interrupt groups whose ring masks are defined in hardware parameters.
- Peer create/delete flows call `ath11k_dp_peer_setup()` and `ath11k_dp_peer_cleanup()` after control-plane peer objects exist.
- VDEV setup calls `ath11k_dp_vdev_tx_attach()` to prepare metadata used later by TCL TX descriptors.
- `debugfs_sta.c` and other modules rely indirectly on this file through HTT connection state and TX completion paths.

## Risks

- SRNG setup failure after DMA allocation returns without freeing the just-allocated ring in `ath11k_dp_srng_setup()`; callers generally run broader cleanup, so error-path ownership must remain consistent.
- Ring-to-MSI group calculation depends on hardware ring masks and ring numbering adjustments. A wrong group means interrupts may not arrive or may be routed incorrectly.
- `ath11k_dp_service_srng()` processes only the highest set REO destination ring per group via `fls()`; this relies on ring-mask grouping assumptions.
- Link descriptor sizing and scatter setup are sensitive to alignment, bank limits, and firmware/HAL expectations. Off-by-one errors can corrupt idle descriptor lists.
- Pending TX cleanup unmaps DMA using SKB control-block state; stale or double-cleaned SKBs would cause DMA lifecycle errors.
- Shadow timers require SRNG locks in start paths and correct deletion during cleanup to avoid updating freed rings.

## Test And Build Signals

- Build signal: full ath11k compilation should catch HAL/API signature mismatches, missing prototypes, and exported symbol issues.
- Bring-up smoke signal: HTT service connects, SRNG setup logs no warnings, and `ath11k_dp_alloc()` returns zero for supported hardware parameters.
- Runtime datapath signal: NAPI servicing should process TX completions and RX packets without budget stalls, ring backpressure, or RX refill starvation.
- Error-path testing should inject allocation failures in ring, descriptor bank, and TX status allocation paths to confirm cleanup does not leak DMA memory or IDRs.
- Peer lifecycle testing should create/delete peers across all TIDs and verify RX TID cleanup plus default routing WMI failures are handled.

# Research: sources/linux/drivers/net/wireless/ath/ath11k/ce.c

## Purpose
`ce.c` implements ath11k Copy Engine host-side ring management. Copy Engines move HTC, WMI, HTT, pktlog, and control traffic between host and target firmware. The file defines host CE configurations for supported hardware families, allocates and initializes CE SRNGs, sends SKBs to firmware, processes TX/RX completions, replenishes RX buffers, and manages shadow-register workarounds.

## Important APIs and data structures
- `ath11k_host_ce_config_ipq8074`, `ath11k_host_ce_config_qca6390`, and `ath11k_host_ce_config_qcn9074` describe CE direction, ring depth, maximum buffer size, interrupt policy, and callbacks.
- `ath11k_ce_alloc_pipes()`, `ath11k_ce_init_pipes()`, `ath11k_ce_free_pipes()`, and `ath11k_ce_cleanup_pipes()` own the CE lifecycle.
- `ath11k_ce_send()` maps a prepared SKB descriptor into a source ring and returns `-ENOBUFS`/`-ESHUTDOWN` on pressure or crash flush.
- `ath11k_ce_per_engine_service()` dispatches TX and RX completion processing for one CE.
- `ath11k_ce_rx_post_buf()` and `ath11k_ce_rx_replenish_retry()` keep destination rings stocked.
- `ath11k_ce_get_shadow_config()` and `ath11k_ce_stop_shadow_timers()` integrate CE rings with hardware shadow register support.

## Control flow
Allocation initializes `ab->ce.ce_lock`, iterates configured CE pipes, and allocates coherent descriptor rings for source, destination, and destination-status rings as required. Initialization calls `ath11k_hal_srng_setup()` for each ring type, sets interrupt thresholds/MSI fields, and initializes software indices. Sending checks disabled-interrupt pipe pressure, rejects crash flush, locks CE and SRNG state, obtains a source descriptor, writes DMA address/length/transfer id, records the SKB, advances the write index, and may start a shadow timer. Completion service reaps source descriptors for TX callbacks and destination status descriptors for RX callbacks; RX buffers are unmapped, length-checked, queued to the receive callback, and replenished.

## Dependencies
The implementation depends on HAL SRNG and CE descriptor helpers, DMA mapping, SKB allocation/freeing, spinlocks, timers, and ath11k HTC/DP callbacks referenced by CE configs. It also depends on hardware params from `core.c` for CE count, CE attributes, shadow support, credit flow behavior, and MSI plumbing through HIF/PCI helpers.

## Integration points
Bus drivers such as `ahb.c` and PCI/PCIC code invoke CE service from IRQ/tasklet paths and call CE lifecycle functions during probe/start/stop. `core.c` starts firmware with CE shadow config, initializes CE pipes after QMI firmware start, and cleans CE state during recovery. HTC and datapath layers supply callbacks for received and completed packets.

## Risks
Ring index invariants and lock ordering are critical because CE rings are shared among IRQ/tasklet, timer, and send paths. RX replenish failures rely on a timer retry; persistent allocation or DMA failures can stall firmware messages. Disabled-interrupt pipes must be polled often enough to avoid ring exhaustion. Cleanup explicitly notes that not all TX buffers are cleaned for every pipe, so changes around shutdown/recovery need leak and double-unmap scrutiny. Shadow workaround handling is currently CE4-specific.

## Test/build signals
Build signals include successful compilation with little- and big-endian configurations, since byte-swap flags differ. Runtime signals include firmware boot completing HTC/WMI handshakes, CE debug logs for TX/RX lengths under `ATH11K_DBG_CE`, no RX replenish retry storms, and clean recovery/remove without DMA mapping warnings.

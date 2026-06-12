# Research: sources/linux/drivers/net/ethernet/sfc/siena/tx_common.c

## Purpose
`tx_common.c` provides shared Siena TX queue lifecycle, descriptor completion, DMA mapping, unwind, and software TSO fallback logic used by the TX fast path and channel teardown.

## Important APIs/data structures
- `efx_siena_probe_tx_queue()`, `efx_siena_init_tx_queue()`, `efx_siena_fini_tx_queue()`, and `efx_siena_remove_tx_queue()` manage software rings, copybreak pages, hardware rings, and queue state.
- `efx_siena_xmit_done()` and `efx_siena_xmit_done_check_empty()` process TX completions, update completion counters, wake stopped netdev queues, and maintain empty-read markers.
- `efx_siena_enqueue_unwind()` reverses partially inserted descriptors after mapping/enqueue failure.
- `efx_siena_tx_map_chunk()` and `efx_siena_tx_map_data()` split DMA ranges into NIC-limited descriptors and attach unmap/SKB ownership to final descriptors.
- `efx_siena_tx_max_skb_descs()` and `efx_siena_tx_tso_fallback()` support queue sizing and fallback segmentation.

## Control flow
Probe sizes the ring to a power of two, allocates `tx_queue->buffer` and copybreak page descriptors, calls the NIC-specific TX probe, and registers the queue by type on the channel. Init zeros producer/consumer counters, timestamp state, XDP mode, TSO version, initializes the hardware ring, and marks the queue initialized.

Completion walks descriptors up to the event-provided index, validates each buffer is in use, unmaps DMA, consumes SKBs or returns XDP frames, updates byte/packet counters, and wakes the core TX queue if ring occupancy dropped below the wake threshold. Fini drains descriptors up to `write_count` and resets the netdev TX queue.

Mapping first maps linear SKB data, optionally splits out a TSO header descriptor, then loops through fragments, mapping each page fragment and setting unmap metadata on the final descriptor for each DMA mapping. The final descriptor stores the SKB and `EFX_TX_BUF_SKB`.

## Dependencies
The file depends on TX queue and buffer structures from `net_driver.h`, hardware operations through `efx_nic_*` and `efx->type->tx_limit_len`, DMA mapping APIs, PTP timestamp conversion, GSO segmentation, and common allocation/free helpers.

## Integration points
`tx.c` uses mapping, unwind, and TSO fallback helpers. Event processing calls `efx_siena_xmit_done()` for TX completion events. Channel setup/teardown calls the probe/init/fini/remove helpers. PTP timestamp completion is integrated through timestamp fields stored on `struct efx_tx_queue`.

## Risks
DMA unmap metadata must be placed on the correct final descriptor for each mapping; mistakes leak mappings or unmap the wrong address. Completion index validation triggers a reset on spurious completions. Queue wakeup ordering uses barriers. `efx_siena_tx_map_data()` can return an error after some descriptors were inserted, so callers must unwind. The source snapshot includes a duplicated `likely(netif_device_present())` line around wakeup logic, which is a build risk if literal.

## Test/build signals
Runtime signals include TX completion counters, merge event counters, netdev queue wakeups, reset scheduling on spurious completions, PTP hardware timestamps, and clean channel teardown without DMA leaks. Build signals include prototypes from `tx_common.h`, `efx_nic_*` TX operations, and SKB/GSO APIs.

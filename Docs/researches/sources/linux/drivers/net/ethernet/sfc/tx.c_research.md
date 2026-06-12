# Research: sources/linux/drivers/net/ethernet/sfc/tx.c

## Purpose
This file implements the main SFC transmit path for SKBs and XDP frames. It chooses checksum-specific TX queues, handles PTP timestamp diversion, maps or copies packet data, manages optional PIO/copybreak paths, pushes descriptors to hardware, and processes single completions.

## Important APIs/Data Structures
Key public functions are `__efx_enqueue_skb()`, `efx_xdp_tx_buffers()`, `efx_hard_start_xmit()`, `efx_xmit_done_single()`, and `efx_init_tx_queue_core_txq()`. Internal helpers include `efx_tx_maybe_stop_queue()`, `efx_enqueue_skb_copy()`, optional PIO helpers, and `efx_tx_send_pending()`. Core state lives in `struct efx_tx_queue`, `struct efx_tx_buffer`, `struct efx_channel`, SKBs, and XDP frames.

## Control Flow
`efx_hard_start_xmit()` selects the queue by SKB queue mapping and checksum type, sends PTP packets to the PTP path when required, then calls `__efx_enqueue_skb()`. Enqueue handles GSO first through TSO v1/v2 or software fallback, then optional PIO or copybreak, then general DMA mapping via `efx_tx_map_data()`. It timestamps, may stop the netdev queue on fill thresholds, marks pending work, and pushes descriptors when `xmit_more` allows. XDP TX maps each frame into one descriptor on the per-CPU XDP queue and optionally flushes. Single completion walks buffers until the SKB marker, dequeues resources, updates counters, and checks empty state.

## Dependencies
It depends on kernel networking and DMA APIs, `net_driver.h`, `efx.h`, `io.h`, `nic.h`, `tx.h`, `tx_common.h`, `workarounds.h`, and `ef10_regs.h`. It also depends on external TSO v2 and PTP helpers declared elsewhere in the driver.

## Integration Points
Netdevice integration is `ndo_start_xmit` through `efx_hard_start_xmit()`. XDP integration is `efx_xdp_tx_buffers()` for XDP TX/redirect. Hardware integration is descriptor push through `efx_nic_push_buffers()` and queue-specific descriptor generation through helpers in `tx_common.c`, `tx_tso.c`, and EF10 code.

## Risks
Queue stop/wake relies on memory barriers around `read_count` and netdev queue state. DMA mapping errors unwind descriptors and consume the SKB. XDP queue selection depends on CPU index and configured XDP queue mode. PIO is conditional and requires empty queues and careful aligned writes.

## Test/Build Signals
Build signals include optional `EFX_USE_PIO`, TSO v1/v2 helper availability, and PTP helper symbols. Runtime signals include TX queue stop/wake behavior, `tso_fallbacks`, copybreak and PIO counters, XDP completion counters, and reset scheduling on spurious single completions.

# Research: sources/linux/drivers/net/ethernet/sfc/siena/efx.h

## Purpose
`efx.h` is the Siena driver's central internal interface for TX/RX, filters, RSS, ethtool, IRQ moderation, software stats, MTD stubs, netdevice attach/detach helpers, and XDP transmit.

## Important APIs/data structures
The header declares TX entry points such as `efx_siena_hard_start_xmit()`, `__efx_siena_enqueue_skb()`, and `efx_siena_init_tx_queue_core_txq()`. The inline `efx_enqueue_skb()` dispatches through `efx->type->tx_enqueue` with `INDIRECT_CALL_1`.

RX declarations include `__efx_siena_rx_packet()`, `efx_siena_rx_packet()`, and `efx_rx_flush_packet()`. Queue sizing constants include `EFX_TSO_MAX_SEGS`, `EFX_RXQ_MIN_ENT`, `EFX_TXQ_MIN_ENT()`, and `EFX_TXQ_MAX_ENT()`.

Filter wrappers call `efx->type` methods for insert, remove, get, count, ID limit, and ID enumeration. RSS helpers include `efx_rss_enabled()` and `efx_rss_active()`. Global functions cover IRQ moderation and stats. Conditional MTD helpers compile to real declarations or no-op stubs based on `CONFIG_SFC_SIENA_MTD`.

## Control flow
Most control flow is inline dispatch. TX enqueue and filter operations route to NIC-type callbacks. `efx_device_detach_sync()` locks TX queues while detaching the netdevice so the scheduler stops predictably. `efx_device_attach_if_not_resetting()` reattaches only when the NIC is not disabled and no reset is pending.

## Dependencies
The header depends on `net_driver.h`, `filter.h`, `linux/indirect_call_wrapper.h`, and config symbols for MTD and SR-IOV.

## Integration points
`efx.c`, `efx_common.c`, `efx_channels.c`, `selftest.c`, and ethtool code include this header to share internal helper contracts. It bridges generic driver paths to NIC-type-specific callbacks and exposes common queue limits to ethtool ring configuration.

## Risks
Inline callback wrappers assume `efx->type` function pointers are valid. Queue sizing macros depend on `efx_siena_tx_max_skb_descs()` and workaround state, so misuse before NIC type initialization can be unsafe. Attach/detach helpers affect netdevice scheduler state and must be paired with reset/open/stop ordering.

## Test/build signals
Compilation validates callback declarations and configuration-specific stubs. Runtime validation comes from TX/RX operation, ethtool filter manipulation, ring parameter changes, MTD feature presence/absence, and XDP transmit behavior.

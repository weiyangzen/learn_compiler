# Research: sources/linux/drivers/net/ethernet/sfc/siena/tx.c

## Purpose
`tx.c` implements the Siena transmit fast path for SKBs and XDP frames, including copybreak handling, queue stop/wake prevention, PTP timestamp special handling, XDP TX, and mqprio traffic-class setup.

## Important APIs/data structures
- `__efx_siena_enqueue_skb()` maps or copies an SKB into a selected `struct efx_tx_queue` and hands descriptors to hardware.
- `efx_siena_hard_start_xmit()` is the netdev transmit entry point.
- `efx_siena_xdp_tx_buffers()` sends one or more `xdp_frame` objects on per-CPU XDP TX queues.
- `efx_siena_init_tx_queue_core_txq()` maps driver TX queues to core netdev TX queues.
- `efx_siena_setup_tc()` supports `TC_SETUP_QDISC_MQPRIO` for Siena high-priority queues.
- Internal helpers include `efx_tx_get_copy_buffer()`, `efx_tx_maybe_stop_queue()`, `efx_enqueue_skb_copy()`, and `efx_tx_send_pending()`.

## Control flow
Normal SKB TX starts in `efx_siena_hard_start_xmit()`, which chooses a queue mapping and checksum queue type via `efx_tx_csum_type_skb()`. PTP event packets force pending descriptors out before deferring to PTP TX. Otherwise the selected queue is passed to `__efx_siena_enqueue_skb()`.

`__efx_siena_enqueue_skb()` handles GSO through software TSO fallback, copies short fragmented packets into a copy buffer when appropriate, maps DMA data through `efx_siena_tx_map_data()`, maybe stops the netdev queue, marks descriptors pending, and pushes the doorbell according to `xmit_more`. Error handling unwinds descriptors and consumes the SKB.

XDP TX validates CPU queue availability and initialization, optionally takes the hard TX lock for borrowed/shared queues, checks ring space, DMA-maps each frame as one descriptor, records XDP completion metadata, and flushes hardware if requested.

## Dependencies
The file depends on `net_driver.h`, `efx.h`, I/O and NIC helpers, checksum classification from `tx.h`, common TX mapping/completion helpers from `tx_common.h`, PTP helpers, XDP frame APIs, DMA mapping, and netdev queue APIs.

## Integration points
The NIC type in `siena.c` uses `__efx_siena_enqueue_skb` as `.tx_enqueue`. The netdev transmit op calls `efx_siena_hard_start_xmit()`. Self-test loopback uses `efx_enqueue_skb()` to target specific TX queues. XDP redirect/TX paths call `efx_siena_xdp_tx_buffers()`.

## Risks
Queue stop/start ordering relies on memory barriers to avoid lost wakeups. Copy-buffer allocation uses GFP_ATOMIC and per-ring copy pages. XDP borrowed queues must not leave a core TX queue permanently stopped. TSO fallback consumes the original SKB after segmentation. The source snapshot contains a duplicated `if (unlikely(n && !xdpfs))` line; if literal, it is suspicious but may still compile depending on exact context.

## Test/build signals
Runtime signals include TX packet counters, copybreak counters, TSO fallback counters, XDP TX return counts/errors, and netdev queue stop/wake behavior under ring pressure. Build signals include matching prototypes for `__efx_siena_enqueue_skb()`, PTP helpers, XDP queue fields, and `TC_SETUP_QDISC_MQPRIO` support.

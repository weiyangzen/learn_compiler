# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_ptp.c

## Purpose
Provides Sparx5 PTP hardware clock support, hardware timestamp configuration, TX two-step timestamp matching, RX timestamp reconstruction, and PHC time adjustment.

## Important APIs/Data Structures
Important APIs are `sparx5_ptp_hwtstamp_set/get()`, `sparx5_ptp_txtstamp_request()`, `sparx5_ptp_txtstamp_release()`, `sparx5_get_hwtimestamp()`, `sparx5_ptp_irq_handler()`, `sparx5_ptp_gettime64()`, `sparx5_ptp_init()`, `sparx5_ptp_deinit()`, and `sparx5_ptp_rxtstamp()`. The file uses `struct sparx5_phc`, per-port `tx_skbs`, `ptp_clock_info`, `ptp_clock_register()`, and `SPARX5_SKB_CB()` timestamp IDs.

## Control Flow
Initialization requests the threaded PTP IRQ when supported, registers PHCs, initializes locks, programs nominal TOD increments, enables domains, and initializes per-port timestamp queues. TX timestamp request classifies the SKB as PTP, decides one-step/two-step/no-op rewrite, allocates a timestamp ID for two-step packets, and queues the SKB. The IRQ reads REW timestamp FIFO entries, matches by port and timestamp ID, reconstructs full time, reports `skb_tstamp_tx()`, and frees the SKB. RX stamping combines the IFH nanosecond timestamp with current PHC seconds.

## Dependencies
Depends on `linux/ptp_classify.h`, PTP clock APIs, register macros, packet TX IFH fields, and `sparx5->data->ops->ptp_irq_handler`.

## Integration Points
Netdev hwtstamp ops call hwtstamp get/set. Packet TX calls `sparx5_ptp_txtstamp_request()` before injection. Packet RX calls `sparx5_ptp_rxtstamp()`. QoS uses `sparx5_ptp_gettime64()` to compute future base times.

## Risks
PTP is rejected on bridged ports to avoid duplicate transparent-clock frames. TX timestamp IDs are finite and guarded by `ptp_ts_id_lock`; lost IRQs or stale SKBs can exhaust IDs until timeout cleanup. RX timestamp reconstruction can be off by a second if PHC seconds roll over unexpectedly.

## Test/Build Signals
Runtime signals include `ethtool -T`, `phc2sys`/`ptp4l`, TX timestamp delivery, RX timestamp presence, adjtime/adjfine behavior, and no queued SKB leaks on deinit. Build checks cover kernel PTP callback signatures.

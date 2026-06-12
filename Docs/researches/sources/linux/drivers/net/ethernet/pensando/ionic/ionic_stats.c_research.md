# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_stats.c

## Purpose
- Provides the Ionic driver's ethtool statistics group implementation.
- Aggregates LIF, firmware port, TX queue, RX queue, timestamp queue, and XDP counters into ordered string and value arrays.

## Important APIs/Data Structures
- Descriptor tables map stat names to offsets: `ionic_lif_stats_desc`, `ionic_port_stats_desc`, `ionic_tx_stats_desc`, and `ionic_rx_stats_desc`.
- `ionic_get_lif_stats()` builds aggregate software LIF statistics from per-queue counters and `ionic_get_stats64()`.
- `ionic_sw_stats_get_count()`, `ionic_sw_stats_get_strings()`, and `ionic_sw_stats_get_values()` implement the stats group interface.
- `ionic_stats_groups[]` exports the single software stats group and `ionic_num_stats_grps` exports its count.
- `MAX_Q(lif)` uses `netdev->real_num_tx_queues` as the common TX/RX queue iteration bound.

## Control Flow
- Count calculation starts with aggregate LIF and port stat counts, then adds TX and RX stat counts for each active queue plus optional hardware timestamp queues.
- String generation emits aggregate names, port names, `tx_<q>_<name>` strings, optional timestamp TX queue names, `rx_<q>_<name>` strings, and optional timestamp RX queue names in the same order.
- Value generation mirrors the exact string order: aggregate LIF values, little-endian firmware port values, per-TX queue values, optional timestamp TX values, per-RX queue values, and optional timestamp RX values.
- Queue aggregation adds per-queue software counters into a temporary `struct ionic_lif_sw_stats`, then appends selected netdev error/drop counters.

## Dependencies
- Depends on `ionic.h`, `ionic_lif.h`, and `ionic_stats.h` for LIF, queue stats, port stats, and descriptor macros.
- Uses ethtool helpers `ethtool_puts()` and `ethtool_sprintf()`.
- Reads firmware port stats from `lif->ionic->idev.port_info->stats`, converting little-endian 64-bit fields.

## Integration Points
- Consumed by the Ionic ethtool implementation through the exported `ionic_stats_groups` table.
- Uses TX/RX stats populated by `ionic_txrx.c` and netdev stats populated by the wider driver.
- Optional hardware timestamp queue reporting integrates with `lif->hwstamp_txq` and `lif->hwstamp_rxq`.

## Risks
- String and value order must stay exactly aligned; adding or reordering descriptors requires matching updates across count, string, and value paths.
- `MAX_Q(lif)` assumes RX queue stats match `real_num_tx_queues`; queue topology changes must preserve that invariant.
- Direct offset-based reads rely on descriptor type correctness and field width being `u64` or little-endian `__le64` as selected.

## Test/Build Signals
- Build signal is successful compilation with all referenced stats fields present in the associated structures.
- Runtime signal is `ethtool -S` showing a stable count, names aligned with values, and no buffer overrun warnings.
- Useful tests include enabling/disabling hardware timestamp queues and verifying XDP/TX/RX counters change under traffic.

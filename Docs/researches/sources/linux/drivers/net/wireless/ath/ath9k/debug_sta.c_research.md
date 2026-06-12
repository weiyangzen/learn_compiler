# Research: sources/linux/drivers/net/wireless/ath/ath9k/debug_sta.c

## Purpose
`debug_sta.c` implements per-station debugfs files for aggregation state and received-rate statistics, plus runtime RX rate accounting per `ath_node`.

## Important APIs/Data Structures
- Public APIs are `ath_debug_rate_stats()` and `ath9k_sta_add_debugfs()`.
- Debugfs files are `node_aggr` and `node_recv`.
- Uses `struct ath_node`, `struct ath_atx_tid`, `struct ath_txq`, `struct ath_rx_rate_stats`, and mac80211 `struct ieee80211_sta`.
- Rate stats track HT20/HT40, SGI/LGI per MCS, OFDM counts, and CCK long/short preamble counts.

## Control Flow
- `ath_debug_rate_stats()` ignores non-data frames, finds the station by transmitter address under RCU, then classifies the receive status as HT, CCK, or OFDM and increments the matching per-node bucket.
- `read_file_node_aggr()` prints max AMPDU, MPDU density, and active TID aggregation window/scheduling state under TX queue locks.
- `read_file_node_recv()` prints HT rate counters for HT stations and legacy CCK/OFDM counters for the current band.
- `ath9k_sta_add_debugfs()` attaches both files to the station debugfs directory.

## Dependencies
- Depends on `ath9k.h`, mac80211 station lookup, RX status metadata populated by common RX processing, and TX aggregation structures.
- `ath_debug_rate_stats()` is conditionally declared by `debug.h` under `CONFIG_ATH9K_STATION_STATISTICS`.

## Integration Points
- RX processing paths call `ath_debug_rate_stats()` after rate metadata has been decoded.
- mac80211 station debugfs registration calls `ath9k_sta_add_debugfs()`.
- Aggregation data comes from ath9k TX BA/TID state.

## Risks
- Rate indexing assumes `rxs->rate_idx` matches HT/CCK/OFDM table bounds; HT has an explicit bound check.
- Current channel band is used when formatting and classifying OFDM/CCK, which may be ambiguous during channel changes.
- Aggregation readout must lock TX queues while inspecting TID state.

## Test/Build Signals
- Build depends on station statistics config for rate accounting.
- Runtime signals include station debugfs `node_aggr`/`node_recv` files and counters increasing under RX traffic at expected rates.

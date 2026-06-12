# Research: sources/linux/net/mac80211/rc80211_minstrel_ht.c

## Purpose

`rc80211_minstrel_ht.c` implements the minstrel HT/VHT software rate-control algorithm for mac80211. It groups rates by PHY mode, bandwidth, guard interval, and stream count; tracks success probability and throughput; samples alternative rates; computes retry counts; installs station rate tables; and registers the algorithm as `minstrel_ht`.

## Important APIs/Data Structures

- `mac80211_minstrel_ht` is the `rate_control_ops` implementation registered by `rc80211_minstrel_init()`.
- `minstrel_mcs_groups[]` describes HT, legacy CCK/OFDM, and VHT groups with flags, streams, bandwidth, shifts, and per-rate durations.
- `sample_table` provides randomized per-group sample order.
- `minstrel_ht_update_caps()` rebuilds supported-rate bitmaps and initial stats for a station.
- `minstrel_ht_tx_status()` consumes TX status and updates attempts/success counters.
- `minstrel_ht_update_stats()` recalculates probabilities, throughput choices, probability choices, and sample buckets.
- `minstrel_ht_update_rates()` installs a `struct ieee80211_sta_rates` retry table through `rate_control_set_rates()`.
- `minstrel_ht_get_rate()` injects probe rates into individual frames.

## Control Flow

Initialization builds randomized sample tables and registers the algorithm. Allocation initializes global settings such as contention windows, segment size, retry limit, update interval, hardware pointer, and legacy bitrate index maps.

Station capability updates clear station-private minstrel state, compute ACK/overhead durations, derive LDPC/STBC TX flags, fill supported bitmaps for HT/VHT/CCK/OFDM according to STA capabilities, bandwidth, SMPS, short GI, and `minstrel_vht_only`, then computes initial stats and installs rates.

TX status ignores no-ACK and unusable aggregate status, normalizes non-AMPDU status into one-frame aggregates, increments total/sample packet counters, maps each reported retry rate to minstrel stats, adds attempts for every tried rate, adds success to the last valid rate, handles sudden spatial multiplexing failure by downgrading max throughput rates, periodically updates stats, and refreshes the rate table when needed.

Rate selection uses the installed station table for normal TX. `get_rate()` only injects sampling probes at `MINSTREL_SAMPLE_INTERVAL`, skips fixed-rate mode and protected EAPOL on single-rate hardware, chooses a sample category sequence, verifies CCK preamble compatibility, marks the SKB as a probe, and writes one probe rate.

## Dependencies

The file depends on `rate.c` for registration and `rate_control_set_rates()`, `rc80211_minstrel_ht.h` for structs/macros, mac80211 station capabilities and TX status formats, supported-band bitrate tables, aggregation recalculation, random bytes, debugfs config for fixed rate, module parameters, and timing via `jiffies`.

## Integration Points

The algorithm plugs into the generic rate-control framework through `rate_control_ops`. It publishes expected throughput to mac80211 users, adjusts `sta->deflink.agg.max_rc_amsdu_len`, triggers aggregate recalculation, and supports per-controller debugfs fixed-rate control. Debugfs station statistics are implemented in `rc80211_minstrel_ht_debugfs.c`.

## Risks

Rate indexing is compact and group-dependent; mistakes in `MI_RATE`, HT/VHT group mapping, or legacy bitrate maps can update the wrong stats or program invalid retry tables. Probability filtering and throughput math use scaled integers and duration shifts, so overflow and unit assumptions matter. Status parsing supports both legacy `info->status.rates` and extended `st->rates`; mismatched driver status can undercount or overcount attempts. Fixed-rate debugfs forces all best rates to the configured internal index and can bypass normal adaptation.

## Test/Build Signals

Build signals include `rate_control_ops` changes, station capability field changes, TX status struct changes, and aggregation API changes. Runtime signals include WARNs for invalid VHT/HT combinations, missing status validity, and debugfs fixed-rate effects. Useful tests include HT/VHT capability matrix initialization, CCK/OFDM fallback on non-HT stations, TX status accounting for AMPDU and non-AMPDU, sample bucket refill, rate table installation, downgrade on high failure, A-MSDU limit changes, expected throughput reporting, and registration/unregistration.

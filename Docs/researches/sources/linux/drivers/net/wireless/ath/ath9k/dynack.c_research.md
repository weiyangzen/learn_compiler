# Research: sources/linux/drivers/net/wireless/ath/ath9k/dynack.c

## Purpose
`dynack.c` implements dynamic ACK timeout estimation for ath9k. It samples outgoing frame status timestamps and received ACK timestamps, estimates per-station ACK delay using EWMA, and programs ACK/CTS timeout plus slottime to support longer links or narrow channel modes.

## Important APIs/Data Structures
- Public APIs are `ath_dynack_sample_tx_ts()`, `ath_dynack_sample_ack_ts()`, `ath_dynack_node_init()`, `ath_dynack_node_deinit()`, `ath_dynack_reset()`, and `ath_dynack_init()`.
- `struct ath_dynack` stores enable state, current ACK timeout, late-timeout deadline, node list, queue lock, and TX/ACK ring buffers.
- `struct ath_node::ackto` stores per-station timeout estimates.
- Constants `COMPUTE_TO`, `LATEACK_DELAY`, `EWMA_LEVEL`, and `EWMA_DIV` control recomputation cadence and smoothing.

## Control Flow
- TX sampling ignores disabled dynack and no-ACK frames, handles late ACK association/auth failures by temporarily programming max timeout, records TX timestamp/duration/address, adjusts legacy duration by SIFS, advances the TX ring, and tries to compute timeouts.
- ACK sampling ignores disabled dynack and ACKs outside the BSSID mask, records ACK timestamp in the ACK ring, and tries computation.
- Timeout computation pairs TX and ACK ring heads, computes ACK delay after frame duration, filters values below the max timeout for the channel width, finds the destination station, updates its EWMA, and periodically sets the global timeout to the maximum node value.
- Reset clears rings, sets max timeout for the current channel, propagates to nodes, and programs hardware.
- Init clears state, initializes lock/list, sets default timeout, and advertises `NL80211_FEATURE_ACKTO_ESTIMATION`.

## Dependencies
- Depends on `ath9k.h`, `hw.h`, `dynack.h`, mac80211 station lookup, TX status metadata, rate tables, BSSID mask, jiffies, and hardware timeout/slottime setters.

## Integration Points
- TX completion paths call `ath_dynack_sample_tx_ts()`.
- RX ACK paths call `ath_dynack_sample_ack_ts()`.
- Station lifecycle calls node init/deinit.
- Debugfs `ack_to` in `debug.c` displays current timeout and automatic/static state.
- Wiphy feature exposure tells userspace/mac80211 ACK timeout estimation is available.

## Risks
- Ring pairing assumes timestamp ordering between transmitted frames and received ACKs; reordering can skew estimates.
- BSSID mask filtering must match current virtual interface addressing or valid ACKs are ignored.
- Slottime derived from timeout changes contention behavior, not just ACK wait.
- Late-ACK handling for association/auth frames temporarily applies max timeout and suppresses recompute.

## Test/Build Signals
- Build depends on `CONFIG_ATH9K_DYNACK` and `dynack.h` declarations.
- Runtime signals include changing `ack_to` debugfs output, stable associations over long-distance/narrow channels, and DYNACK debug logs showing paired samples and timeout updates.

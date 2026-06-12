# Research: sources/linux/drivers/net/wireless/ath/ath9k/dfs.c

## Purpose
`dfs.c` processes DFS radar PHY-error reports for ath9k certified DFS builds. It extracts radar pulse metadata, filters invalid events, detects chirping from FFT samples, feeds the DFS pattern detector, and notifies mac80211 when radar is detected.

## Important APIs/Data Structures
- Public API is `ath9k_dfs_process_phyerr()`.
- Private `struct ath_radar_data` holds pulse bandwidth info, RSSI, extension RSSI, and primary/extension pulse lengths.
- Private packed FFT structs `ath9k_dfs_fft_20` and `ath9k_dfs_fft_40` support chirp detection.
- `struct pulse_event` is passed to `struct dfs_pattern_detector`.
- DFS counters are updated through `DFS_STAT_INC()`.

## Control Flow
- PHY-error processing increments total pulse count, rejects non-radar PHY errors and zero-length payloads, sanitizes signed RSSI bytes, extracts the trailing three radar-info bytes, and builds a pulse event.
- Postprocessing masks bandwidth info, selects primary/extension/both-channel pulse duration, rejects bogus bandwidth info or invalid RSSI, converts duration to microseconds, and records pulse stats.
- Chirp detection runs only for pulse widths in the configured chirp range and checks max-bin deltas across at least four FFT samples.
- Valid primary-channel pulses and HT40 extension-channel pulses are separately fed to the pattern detector; detector hits call `ieee80211_radar_detected()`.

## Dependencies
- Depends on `hw.h`, `hw-ops.h`, `ath9k.h`, `dfs.h`, `dfs_debug.h`, and `../dfs_pattern_detector.h`.
- Uses channel flags for HT40, HT40 plus/minus, and fast-clock duration conversion.

## Integration Points
- RX PHY-error handling calls `ath9k_dfs_process_phyerr()` when certified DFS is enabled.
- `channel.c` enables PHY radar/error filters on DFS channels.
- DFS debugfs reads counters incremented here.
- mac80211 regulatory handling is notified through `ieee80211_radar_detected()`.

## Risks
- Radar payload parsing assumes the last three bytes are bandwidth and pulse lengths; malformed lengths are only guarded by `datalen == 0`.
- Chirp detection must account for hardware garbage bytes and HT40 minus channel swapping.
- RSSI discard thresholds may reject weak but real radar pulses or accept noise depending on hardware behavior.
- False positives trigger regulatory channel evacuation.

## Test/Build Signals
- Built only with `CONFIG_ATH9K_DFS_CERTIFIED`.
- Runtime signals include DFS debug counters, radar simulation/debugfs behavior, detector callbacks, and radar notifications under test pulse injection.

# Research: sources/linux/drivers/net/wireless/ath/ath12k/debugfs_sta.h

## Purpose

`debugfs_sta.h` declares the station debugfs integration point for ath12k link stations and defines the output buffer size used by per-station RX stats.

## Important APIs/Data Structures

- `ATH12K_STA_RX_STATS_BUF_SIZE` sets the per-read temporary buffer size to 16 KiB.
- `ath12k_debugfs_link_sta_op_add(struct ieee80211_hw *hw, struct ieee80211_vif *vif, struct ieee80211_link_sta *link_sta, struct dentry *dir)` is declared only under `CONFIG_ATH12K_DEBUGFS`.

## Control Flow

The header does not implement logic. It makes the station-debugfs add hook available to code that creates mac80211 station debugfs entries. When debugfs is enabled, callers can invoke the hook to populate per-link station files; when debugfs is disabled, no prototype is exposed from this header.

## Dependencies

- Includes `<net/mac80211.h>` for `ieee80211_hw`, `ieee80211_vif`, and `ieee80211_link_sta`.
- Includes `core.h` for ath12k core types used by the implementation.
- Depends on `CONFIG_ATH12K_DEBUGFS` for the exported API declaration.

## Integration Points

- Implemented by `debugfs_sta.c`.
- Connects mac80211 station debugfs setup to ath12k-specific RX stats reporting.
- The implementation uses `ATH12K_STA_RX_STATS_BUF_SIZE` while formatting datapath peer stats.

## Risks

- Consumers must be compiled consistently with `CONFIG_ATH12K_DEBUGFS`; otherwise the hook is unavailable.
- Buffer size is a shared assumption between this header and the formatter. Large future stats additions may require increasing it or moving to seq-file style output.

## Test/Build Signals

- A debugfs-enabled build should resolve `ath12k_debugfs_link_sta_op_add()` and export it from `debugfs_sta.c`.
- A non-debugfs build should not require the symbol through this header.
- Runtime signal is creation of station `rx_stats` and `reset_rx_stats` files when the implementation's enable check succeeds.

# Research: sources/linux/drivers/net/wireless/ath/ath12k/debugfs_sta.c

## Purpose

`debugfs_sta.c` exposes per-link station RX statistics through debugfs when extended RX stats are enabled. It formats counters stored on datapath link peers, provides a write-only reset file, and registers those files under mac80211 station debugfs directories.

## Important APIs/Data Structures

- `ath12k_debugfs_link_sta_op_add()` is the exported registration hook. It adds `rx_stats` and `reset_rx_stats` files for a link station if `ath12k_debugfs_is_extd_rx_stats_enabled(ar)` is true.
- `ath12k_dbg_sta_dump_rx_stats()` is the `rx_stats` read callback. It validates the link station, allocates a temporary output buffer, finds the datapath link peer, and formats `struct ath12k_rx_peer_stats`.
- `ath12k_dbg_sta_dump_rate_stats()` formats nested rate histograms from `struct ath12k_rx_peer_rate_stats`, including EHT, HE, VHT, HT, legacy, NSS, GI, BW, and per-BW/GI/NSS/MCS buckets.
- `ath12k_dbg_sta_reset_rx_stats()` is the `reset_rx_stats` write callback. It accepts a boolean true value and calls `ath12k_dp_link_peer_reset_rx_stats()`.
- `fops_rx_stats` and `fops_reset_rx_stats` bind the read/write handlers to debugfs file operations.

## Control Flow

Registration starts in `ath12k_debugfs_link_sta_op_add()`, which runs under the wiphy lock, resolves the `ath12k` instance for the vif/link, and creates the station debugfs files only when extended RX stats are enabled.

Reading `rx_stats` obtains the link station from `file->private_data`, enters a wiphy guard, validates that the link is present in `ahsta->links_map`, dereferences the link station state, allocates a 16 KiB buffer, and then takes `dp->dp_lock`. Under the datapath lock it looks up the peer by address, reads `peer_stats.rx_stats`, formats all counters, and returns the text via `simple_read_from_buffer`.

Writing `reset_rx_stats` parses a userspace boolean. Only true is accepted. It takes the wiphy lock, validates the link, resolves the datapath, and calls the datapath peer reset helper for the station address.

## Dependencies

- Includes `debugfs_sta.h`, `core.h`, `peer.h`, `debug.h`, `debugfs_htt_stats.h`, `debugfs.h`, and `dp_cmn.h`.
- Depends on mac80211 station/link structures (`ieee80211_hw`, `ieee80211_vif`, `ieee80211_link_sta`) and wiphy locking/dereference helpers.
- Depends on datapath peer lookup and stats storage: `ath12k_dp_link_peer_find_by_addr()` and `ath12k_dp_link_peer_reset_rx_stats()`.
- Uses debugfs helpers, `simple_open`, `default_llseek`, `simple_read_from_buffer`, `kstrtobool_from_user`, and kernel allocation helpers.

## Integration Points

- The file bridges mac80211 station debugfs callbacks to ath12k datapath peer statistics.
- It reads the RX stats populated by RX datapath code and reset through the common datapath peer API declared in `dp_cmn.h`.
- It gates file creation with the wider debugfs configuration path through `ath12k_debugfs_is_extd_rx_stats_enabled()` and `ath12k_debugfs_rx_filter()` behavior elsewhere.

## Risks

- The fixed `ATH12K_STA_RX_STATS_BUF_SIZE` must cover all formatted counters; adding new buckets can truncate output without an explicit failure.
- The read path returns `-ENOENT` when links disappear or peers are missing, which is expected during station teardown but may surprise debugfs consumers.
- The `he_rates_avail` parameter is passed into the rate dump helper but is not used in the function body, suggesting either dead compatibility plumbing or a missed filter.
- Correct lock ordering matters: wiphy protection guards mac80211 link state, while `dp->dp_lock` guards peer stats access.

## Test/Build Signals

- This file is only useful when `CONFIG_ATH12K_DEBUGFS` includes the registration declaration from `debugfs_sta.h`.
- Build signals include successful resolution of RX stats field names and HAL rate constants.
- Runtime validation signals include debugfs file presence only when extended RX stats are enabled, successful `cat rx_stats`, `echo 1 > reset_rx_stats`, and `-ENOENT` behavior during station/link removal.

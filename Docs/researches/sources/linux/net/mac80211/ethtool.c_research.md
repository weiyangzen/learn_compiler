# Research: sources/linux/net/mac80211/ethtool.c

## Purpose

`ethtool.c` exposes a narrow set of mac80211 ethtool operations for wireless net devices. It connects the generic ethtool callbacks to mac80211/cfg80211 data, driver operations, station statistics, and survey data so userspace can query link statistics, ring sizes, driver identity, and register metadata through the netdev ethtool interface.

## Important APIs/Data Structures

- `ieee80211_ethtool_ops` is the exported `struct ethtool_ops` instance installed for mac80211 net devices.
- `ieee80211_set_ringparam()` and `ieee80211_get_ringparam()` translate ethtool ring parameter requests to `drv_set_ringparam()` and `drv_get_ringparam()`.
- `ieee80211_gstrings_sta_stats` defines the fixed mac80211 statistic names prepended to driver-specific ethtool stats.
- `ieee80211_get_sset_count()`, `ieee80211_get_strings()`, and `ieee80211_get_stats()` implement statistics count, names, and values.
- `struct ieee80211_sub_if_data`, `struct ieee80211_local`, `struct sta_info`, `struct station_info`, `struct survey_info`, and `struct ieee80211_chanctx_conf` are the core state containers consumed by the callbacks.
- `IEEE80211_DEV_TO_SUB_IF()` and `wiphy_priv()` recover mac80211-private objects from `struct net_device`.

## Control Flow

Ring configuration callbacks first resolve `ieee80211_local` from the device wiphy and take the wiphy guard before calling driver ring operations. `set_ringparam` rejects unsupported mini and jumbo RX ring values with `-EINVAL`; normal TX/RX pending values are delegated to the driver.

Statistic reporting starts with fixed station stat slots, then appends any driver-provided ethtool stats. For station interfaces, `ieee80211_get_stats()` looks up the associated BSSID station and fills counters from `sta_set_sinfo()` plus direct station fields. For other interface types, it walks `local->sta_list` and accumulates stats for stations attached to the netdev.

Survey stats are collected after station stats. The code finds the active channel from the interface channel context, or from monitor channel state for monitor-only operation, then iterates `drv_get_survey()` until the matching channel is found. Missing survey fields are reported as `0` for channel and `-1` for unavailable numeric measurements. Finally, driver-specific ethtool stats are written after `STA_STATS_LEN`.

Register reporting is deliberately minimal: `get_regs_len` returns zero, and `get_regs` reports the hardware version but no register dump data.

## Dependencies

- Includes `ieee80211_i.h`, `sta_info.h`, and `driver-ops.h`.
- Uses cfg80211 helpers such as `cfg80211_get_drvinfo()` and `cfg80211_calculate_bitrate()`.
- Depends on driver operation shims `drv_set_ringparam()`, `drv_get_ringparam()`, `drv_get_et_sset_count()`, `drv_get_et_strings()`, `drv_get_et_stats()`, and `drv_get_survey()`.
- Requires wiphy serialization for driver callbacks and station/survey traversal.

## Integration Points

- The exported `ieee80211_ethtool_ops` is declared in `ieee80211_i.h` and used by mac80211 interface setup code outside this file.
- Station stats integrate with the station model through `sta_info_get_bss()`, `sta_set_sinfo()`, and `local->sta_list`.
- Survey data integrates with channel context state (`vif.bss_conf.chanctx_conf`) and monitor-only channel state.
- Driver-specific stat names and values are appended after the fixed mac80211 station/survey block, so driver ethtool implementations must match the count and ordering returned through their callbacks.

## Risks

- `ieee80211_get_stats()` relies on `i` matching `STA_STATS_LEN`; adding or reordering fixed stat strings without updating data fill logic will trip the warning or corrupt driver stat offsets.
- Survey iteration assumes `drv_get_survey()` eventually fails if no channel matches; drivers with inconsistent survey channel reporting can leave survey fields unavailable.
- Station stats are aggregated for non-station interfaces but not for all fixed fields, so interpreting these counters requires knowing interface type semantics.
- Noise and signal are cast through `u8`, preserving legacy ethtool unsigned storage but making signed dBm values non-obvious to consumers.

## Test/Build Signals

- Build coverage should catch signature drift in ethtool callbacks, driver-op wrappers, and structure fields.
- Runtime validation can use `ethtool -S <iface>` to check fixed statistic count/order and driver-specific append behavior.
- Ring parameter paths can be exercised with `ethtool -g` and `ethtool -G`; unsupported RX mini/jumbo settings should fail with `EINVAL`.
- Survey output depends on driver support for `get_survey`; missing fields should be visible as `-1` sentinel values in ethtool stats.

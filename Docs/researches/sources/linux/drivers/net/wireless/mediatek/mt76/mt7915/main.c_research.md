# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/main.c

## Purpose

This file is the mac80211 operations layer for the MT7915/MT7916 driver. It translates `ieee80211_ops` callbacks into mt76 state changes, MCU commands, WTBL/WCID bookkeeping, channel changes, key programming, AP/station lifecycle updates, statistics reporting, TWT teardown, radar background control, and optional WED forwarding metadata.

## Important APIs/Data Structures

- `const struct ieee80211_ops mt7915_ops` is the exported mac80211 callback table. It binds callbacks such as `.start`, `.stop`, `.add_interface`, `.bss_info_changed`, `.sta_statistics`, `.ampdu_action`, `.set_radar_background`, and WED forwarding hooks.
- `mt7915_run()` is the non-static bring-up helper declared in `mt7915.h`; `mt7915_start()` wraps it under `dev->mt76.mutex`.
- `struct mt7915_vif`, `struct mt7915_sta`, `struct mt7915_phy`, and `struct mt7915_dev` are the dominant driver-private objects. The file accesses them through `vif->drv_priv`, `sta->drv_priv`, and helpers `mt7915_hw_phy()` / `mt7915_hw_dev()`.
- Interface allocation uses `dev->mt76.vif_mask`, `phy->omac_mask`, `get_omac_idx()`, `mt76_wcid_alloc()`, `mt76_wcid_init()`, and the per-VIF pseudo-station `mvif->sta.wcid`.
- Station lifecycle uses mt76 callbacks `mt7915_mac_sta_add()`, `mt7915_mac_sta_event()`, and `mt7915_mac_sta_remove()`, with WCID state, rate-control work lists, TWT flow cleanup, and firmware `STA_REC_UPDATE` commands.
- User-visible reporting includes `mt7915_get_stats()`, `mt7915_sta_statistics()`, ethtool string/count/stat callbacks, TSF callbacks, antenna callbacks, and SAR/txpower handling.

## Control Flow

- Device start enters `mt7915_start()`, flushes `init_work`, locks `dev->mt76.mutex`, and calls `mt7915_run()`. `mt7915_run()` moves one or both PHY bands out of firmware power-save, enables MAC and noise-floor collection, configures thermal protection, RTS threshold, SKU power limiting, RX path/channel information, marks the PHY running, queues watchdog work, and resets counters for first start.
- Stop cancels `mac_work`, resets testmode, clears the running bit, and disables MAC/power state for the stopped PHY; if no PHY remains running it also powers down the main band.
- Interface add allocates a VIF index and OMAC index, programs device info, allocates a WCID, initializes bitrate masks/capability defaults, programs BSS info and the per-VIF station record, then publishes the WCID through RCU. Interface remove tears those pieces down in reverse, including BSS/STA disconnect commands, mask clearing, RCU removal, poll-list cleanup, and WCID cleanup.
- Channel configuration flows through `mt7915_config()` and `mt7915_set_channel()`. Channel updates can reset testmode, apply DPD calibration, send channel-switch info to firmware, update timing, initialize DFS radar detection, reset CCA/MIB counters, and requeue watchdog work.
- BSS changes are coalesced in `mt7915_bss_info_changed()`: BSSID/association/beacon transitions trigger BSS and STA updates; HT/ERP updates trigger protection TLVs; QoS/beacon changes update firmware TX/EDCA mode; HE OBSS/color and beacon/in-band discovery changes call the matching MCU helpers.
- Station association and authorization are staged in `mt7915_mac_sta_event()`: association creates a connected STA record and rate control setup, authorization optionally drops duplicate AP STA state on other VIFs, and disassociation tears down TWT flows before disconnecting firmware state.

## Dependencies

- mac80211/cfg80211 APIs provide `ieee80211_hw`, `ieee80211_vif`, station callbacks, BSS change flags, channel definitions, SAR, TSF, TWT, radar, and rate reporting structures.
- mt76 core APIs provide device allocation state, WCID management, TX queueing, station state glue, testmode, channel/survey helpers, ethtool aggregation helpers, and WED helpers.
- This file depends heavily on MCU entry points from `mcu.c` via `mt7915.h`: BSS/STA/dev info updates, beacon offload, channel info, protection, txpower, thermal, rate control, OBSS spatial reuse, TWT, radar background, and WED WA stats.
- MAC/PHY helpers implemented outside this file are called for timing, WTBL updates, counter resets, NF enablement, statistics updates, TWT setup/teardown, DFS detector initialization, and TXWI preparation.
- Optional compile-time integration includes `CONFIG_NL80211_TESTMODE`, `CONFIG_MAC80211_DEBUGFS`, and `CONFIG_NET_MEDIATEK_SOC_WED`.

## Integration Points

- `mt7915_ops` is consumed by `mt76_alloc_device()` in `mmio.c`, making this file the primary mac80211-facing contract.
- Firmware integration is indirect through MCU helpers; most mac80211 callbacks end by sending `BSS_INFO_UPDATE`, `STA_REC_UPDATE`, channel, thermal, protection, or txpower commands.
- Shared WCID/WTBL state integrates with TX/RX paths: `mt7915_tx()` selects the correct WCID for skb submission, while station add/remove and interface add/remove keep RCU WCID pointers synchronized.
- Radar integration reaches cfg80211/mac80211 through `mt7915_set_radar_background()` and channel/radar detector setup, while MCU radar events are handled in `mcu.c`.
- WED integration appears in station statistics and `mt7915_net_fill_forward_path()`, which supplies WDMA path metadata when hardware offload is active.

## Risks

- Many callbacks assume `dev->mt76.mutex` protects firmware state, masks, WCID allocation, and hardware programming. Missing the mutex around new MCU or register operations can race with stop, testmode reset, channel switch, or interface teardown.
- Interface allocation has several partial-failure points. The existing flow sets masks and allocates WCIDs before later firmware calls; new exits must unwind consistently or stale VIF/OMAC/WCID state can leak.
- Station state ordering matters. Firmware expects STA basic, WTBL, BF, HT/VHT/HE, MURU, BFee, and group updates at specific phases; changing event order can break association, authorization, or rate control.
- Offload flags are conditional on OMAC index and VIF type. Enabling unsupported encap/header translation paths can produce bad RX/TX behavior on non-AP or extended-BSSID interfaces.
- DFS/radar background state is singleton-like through `dev->rdd2_phy` and `dev->rdd2_chandef`; concurrent requests from multiple PHYs return `-EBUSY` and must keep state coherent.

## Test/Build Signals

- Build signal: successful compilation requires the full `ieee80211_ops` table to match the kernel/mac80211 callback signatures, including optional debugfs, testmode, and WED members under their config guards.
- Runtime bring-up signal: `mt7915_start()` should transition a PHY to `MT76_STATE_RUNNING`, enable MAC, set channel information, and schedule `mac_work` without MCU errors.
- Interface signal: adding/removing AP, station, monitor, mesh, and adhoc VIFs should allocate and release OMAC/WCID entries without `-ENOSPC` leaks.
- Association signal: station connect/authorize/disconnect should create firmware STA records, update rate control, and clear TWT/WCID state on teardown.
- Observability signal: `get_stats`, ethtool stats, station statistics, TSF operations, SAR/txpower updates, and radar-background operations exercise distinct firmware and register paths.

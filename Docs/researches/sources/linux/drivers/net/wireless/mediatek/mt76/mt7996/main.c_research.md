# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/main.c

## Purpose

`main.c` implements the MT7996 mac80211 operations table and the driver-side policy that sits above the low-level MAC/MCU helpers. It starts and stops PHYs, creates and destroys vif links, installs keys, reacts to BSS/link/station state changes, routes TX through the right MLO link/WCID, configures channel/radar/antenna/rate/TSF behavior, reports statistics, exposes ethtool counters, handles TWT teardown requests, and publishes accelerated forwarding paths.

## Important APIs/data structures

- `const struct ieee80211_ops mt7996_ops` is the exported mac80211 operation table for this driver.
- Runtime entry points include `mt7996_run()`, `mt7996_start()`, `mt7996_stop_phy()`, `mt7996_add_interface()`, `mt7996_remove_interface()`, and `mt7996_set_channel()`.
- VIF/link management is centered on `mt7996_vif_link_add()`, `mt7996_vif_link_remove()`, and `mt7996_vif_link_destroy()`, using `struct mt7996_vif`, `struct mt7996_vif_link`, `struct mt76_vif_link`, and per-link BMC `struct mt7996_sta_link`.
- Station/link management includes `mt7996_sta_state()`, `mt7996_mac_sta_add_links()`, `mt7996_mac_sta_remove_link()`, `mt7996_mac_sta_change_links()`, and station event handling for associate, authorize, and disassociate transitions.
- Key management uses `mt7996_set_key()` and `mt7996_set_hw_key()` to translate mac80211 key operations into WCID key indexes and MCU `STA_REC_UPDATE` commands.
- TX routing is implemented by `mt7996_tx()`, which chooses MLO link addresses, offchannel PHY/WCID, and final mt76 TX target.
- Configuration callbacks include filter/monitor setup, BSS/link change handling, beacon updates, channel switch callbacks, BA session operations, RTS threshold, TX power, TSF, coverage class, antenna mask, bitrate mask, and radar background.
- Stats paths include `mt7996_get_stats()`, `mt7996_sta_statistics()`, and ethtool string/count/data callbacks.

## Control flow

PHY runtime setup starts in `mt7996_run()`: enable noise-floor reporting, set RTS threshold, enable radio, configure RX path/channel, enable thermal throttling/protection, mark the PHY running, schedule MAC watchdog work, and reset counters once. `mt7996_add_interface()` starts any selected radio that is not already running, enables monitor/sniffer mode for monitor vifs, then initializes mt76 vif state and offload flags. Interface removal destroys active links, recomputes which radios still have active or monitor vifs, disables monitor mode as needed, and stops unused PHYs.

VIF link addition allocates a vif index, OMAC index, and MLD index, sends device info to firmware, marks masks, initializes the per-link BMC WCID, clears WTBL counters, chooses basic rate tables, initializes bitrate masks, sends BSS info and possibly BMC STA records, publishes the WCID through RCU, reapplies existing group keys, and updates valid-link/default-link state. Removal either immediately destroys offchannel links or, for active AP links, asks firmware to stop MLD link operation and defers final destruction until interface teardown.

Key setup rejects unsupported hardware ciphers, expands a key operation across explicit or active MLO links, chooses normal key index versus BIGTK key index, updates group cipher state on first group key, calls mt76 key setup, sends MCU key updates, and refreshes beacon protection when BIGTK is installed.

BSS/link changes are handled in two layers. `mt7996_vif_cfg_changed()` reacts to association state and refreshes STA-mode BSS/STA records and beacon monitor intervals. `mt7996_link_info_changed()` handles link-specific BSSID/beacon enable, protection, slot timing, multicast/basic/beacon rates, QoS TX settings, OBSS spatial reuse, BSS color, beacon content, in-band discovery, MU group registers, and TX power.

Station state follows mac80211 transitions. NOTEXIST to NONE allocates per-link WCIDs. AUTH to ASSOC sends connect state and rate-control data. ASSOC to AUTHORIZED sends port-secure state. ASSOC back to AUTH tears down TWT flows, disconnects or tears down MLD STA state, disables the WCID, and updates remaining-link bookkeeping. NONE to NOTEXIST flushes all link WCIDs.

TX routing chooses a link ID from mac80211 control flags, station default link, or vif default link. For MLO it rewrites address fields to link-specific station/BSS addresses, picks vif or station WCID, handles remain-on-channel/offchannel WCIDs, resolves the target `mt76_phy`, and calls `mt76_tx()`.

The ops table wires these functions into mac80211 along with mt76-provided channel context, scan, remain-on-channel, wake_tx_queue, release-buffered-frames, survey, antenna get, and optional WED/NPU net setup helpers.

## Dependencies

- mac80211/cfg80211 callbacks, state machines, MLO link APIs, BSS change flags, station state flags, BA/TWT/TSF/radar operations, and ethtool/statistics interfaces.
- mt76 core vif/link/channel-context/TXQ/WCID helpers and scan/remain-on-channel support.
- MT7996 MCU helpers for radio enable, channel info, thermal control, device/BSS/STA records, keys, beacons, TX settings, protection, rate control, BA sessions, radar background, EMLSR mode, and forwarding offload.
- Low-level MAC helpers from `mac.c` for WTBL updates, counter reset, coverage class, beacons, DFS init, station link removal, TWT teardown, and TWT setup.
- Hardware register macros for RX filter, DMA monitor mode, MU group tables, and TSF registers.

## Integration points

- `init.c` publishes `mt7996_ops` through mt76/mac80211 registration.
- `mac.c` consumes state created here: WCIDs, vif links, station links, rate-control lists, TWT flows, beacon update requests, and channel/coverage settings.
- Firmware integration is almost entirely through `mcu.h` functions called under `dev->mt76.mutex`.
- mac80211 integration is through `mt7996_ops`, RCU-protected vif/link/sta pointers, active link iteration helpers, and station/vif driver-private storage sizes configured during init.
- WED/NPU integration appears in forwarding path fill, stats, traffic-control setup callback selection, and phy/HIF selection for accelerated paths.

## Risks

- Link ID bookkeeping is complex. Incorrect default/secondary link updates can route TX queues to a freed WCID or leave MLO address translation inconsistent.
- `mt7996_vif_link_destroy()` initializes key iterator data with `SET_KEY` even though destruction appears to intend cleanup; this deserves scrutiny if key removal bugs appear.
- Many callbacks silently return when a link or PHY cannot be resolved. That avoids crashes but can hide firmware state drift after unusual mac80211 ordering.
- OMAC, vif, MLD, and MLD-remap masks must be updated on every success and failure path; leaks cause later `-ENOSPC` despite free hardware slots.
- Firmware-backed state changes depend on `dev->mt76.mutex`; adding unlocked MCU calls around these paths risks races with reset, channel switch, and link removal.
- Station removal and link removal use RCU plus delayed freeing. Consumers must continue dereferencing through RCU helpers or mutex-protected dereference helpers.
- Monitor mode toggles RX header translation and sniffer mode per PHY; mixed monitor and normal vifs on the same radio require correct active/monitor mask accounting.

## Test/build signals

- Build coverage should include MLO, mesh, WED, NPU, debugfs, and non-WED configurations.
- Interface tests should cover AP, station, monitor, mesh/adhoc where enabled, multi-link add/remove, offchannel remain-on-channel, and radio stop when the last vif disappears.
- Security tests should cover pairwise/group keys, BIGTK beacon protection, unsupported cipher fallback, and multi-link key expansion.
- Station tests should cover add/remove, assoc/authorize/disassoc, MLO link changes, BA session start/stop, 4-address mode, decap offload toggles, and rate-control updates.
- Channel/radar tests should cover channel switch beacons, post-switch BSS RF update, DFS radar background assignment/release, and TX power update on regulatory/BSS changes.
- Stats tests should verify low-level stats, station ACK/rate fields, WED byte/packet counters, and ethtool string/count alignment.

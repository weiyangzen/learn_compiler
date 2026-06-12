# Research: sources/linux/drivers/net/wireless/ti/wlcore/wlcore_i.h

## Purpose
`wlcore_i.h` defines core internal constants, private per-station/per-VIF/link structures, platform bus callbacks, firmware status normalization, scan/filter helpers, driver flags, and iterator macros used throughout the common wlcore driver. It is the internal state schema that `wlcore.h`, `tx.c`, and other wlcore modules rely on.

## Important APIs/Data Structures
- Global constants cover encryption sequence helpers, GEM cipher suite ID, busy-word length, ELP state, default beacon/DTIM values, role/link/rate/template limits, invalid IDs, AP power-save packet limits, queue counts, watermarks, deferred queue limit, power timing, and rate-mask bit offsets.
- `enum wlcore_state`, `enum wl12xx_fw_type`, and firmware-version indexes describe device and firmware state.
- `struct wl_fw_status` is a chip-normalized firmware status snapshot containing interrupt bits, RX/TX counters, link PS/fast bitmaps, released block/packet counters, security PN data, last rate data, log address, and lower-driver private status.
- `struct wl1271_if_operations` abstracts the physical bus with read/write/reset/init/power/block-size callbacks.
- `struct wlcore_platdev_data` carries platform bus callbacks, family firmware/NVS names, clock settings, and suspend-power behavior.
- `struct wl1271_link` stores per-HLID TX queues, firmware packet accounting, address, BA bitmap, last rate, owning VIF, and total freed packet count.
- `struct wl1271_station` is mac80211 station private data with HLID, firmware-added state, in-connection state, and freed-packet tracking.
- `struct wl12xx_vif` is mac80211 VIF private data, including role IDs, STA/AP-specific HLIDs and rate indexes, AP station/link maps, queue counters, channel/rate/security state, power/radar/RX-streaming work, pending-auth work, rate-control update state, and persistent recovery data area.
- Inline conversion helpers map mac80211 `sta`/`vif` private storage to wlcore structures.
- Iteration macros walk all VIFs, continue from a VIF, or filter by STA/AP BSS type.

## Control Flow
This header mainly defines state and inline conversions. Runtime control flow in other files depends on these definitions: TX iterates VIF lists with `wl12xx_for_each_wlvif*()`, dereferences `wl1271_link` queues and `wl12xx_vif` queue counters, checks `wlcore_state`, uses flags such as `WL1271_FLAG_FW_TX_BUSY`, and uses queue watermarks.

Bus and platform setup paths fill `wl1271_if_operations` and `wlcore_platdev_data`. Firmware event paths fill `wl_fw_status`, after lower drivers convert raw firmware status into the normalized fields. mac80211 add-interface and station-state paths allocate and initialize `wl12xx_vif` and `wl1271_station` storage.

## Dependencies
- Includes Linux mutex/completion/spinlock/list/bitops APIs and mac80211.
- Includes wlcore `conf.h` and `ini.h` for access-category counts, configuration, and NVS/INI structures.
- Uses cfg80211/mac80211 constants and types such as `IEEE80211_MAX_SSID_LEN`, `enum nl80211_band`, `enum nl80211_channel_type`, `struct ieee80211_sta_ht_cap`, and `struct ieee80211_vif`.
- Several structures are consumed by `wlcore.h`, which embeds or references them in the top-level device state.

## Integration Points
- `tx.c` uses `WL12XX_INVALID_LINK_ID`, `WLCORE_MAX_LINKS`, `NUM_TX_QUEUES`, `WL1271_PS_STA_MAX_PACKETS`, VIF/link queues, station private data, flags, watermarks, and VIF iteration macros.
- `wlcore/main.c` initializes VIF and station private data sizes and updates link/VIF/station state during interface, station, ROC, and recovery operations.
- Lower bus drivers provide `wl1271_if_operations`; lower chip drivers fill/consume firmware status counters and family data.
- RX filter allocation/flattening function prototypes expose helper implementations to suspend/offload and wake filtering code.

## Risks
- This header defines internal memory layouts embedded in mac80211 private storage. Changes to `struct wl12xx_vif` or `struct wl1271_station` affect recovery, station lifecycle, and all casts from `drv_priv`.
- VIF iteration macros expand into `list_for_each_entry` constructs without braces; callers must use them carefully to avoid control-flow surprises.
- Queue counts and HLID bitmaps must stay synchronized with actual link allocation and freeing, especially during AP station removal and recovery.
- Firmware status pointers inside `struct wl_fw_status` refer to arrays sized by runtime hardware properties; conversion code must set them consistently.
- Constants such as invalid IDs, max links, and queue watermarks are assumed by TX and PS code; changing them can alter firmware-facing behavior.

## Test/Build Signals
- Compile coverage comes from nearly all wlcore, wl12xx, and wl18xx modules because these internal types are widely included.
- Runtime signals include successful interface add/remove, station add/remove, AP/STA role operation, TX/RX accounting, firmware status conversion, RX filtering, recovery, and suspend/resume.
- Structure changes should be tested with mac80211 VIF/station private allocations and with AP-mode multi-station traffic because those paths exercise most link/VIF fields.

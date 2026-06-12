# Research: sources/linux/drivers/net/wireless/ti/wlcore/wlcore.h

## Purpose
`wlcore.h` is the central public/internal header for the common TI wlcore driver. It defines the chip-family operation table, partition/register abstractions, top-level `struct wl1271` device state, core constants, firmware-version helpers, hardware quirks, interrupt trigger bits, and probe/allocation APIs used by wl12xx, wl18xx, and common wlcore modules.

## Important APIs/Data Structures
- `struct wlcore_ops` is the major hardware abstraction table. It contains callbacks for setup, chip/FW identification, boot, command triggering, event handling, TX descriptor operations, RX operations, scan/sched-scan, key setup, channel switch, link priority, smart config, DFS/CAC, and chip-specific data conversion.
- `enum wlcore_partitions`, `struct wlcore_partition`, and `struct wlcore_partition_set` model memory/register partition windows used by bus access code.
- `enum wlcore_registers` identifies logical register slots consumed through per-chip register tables.
- `struct wl1271_stats` stores firmware stats plus retry counters updated by TX completion.
- `struct wl1271` is the top-level driver instance. It holds mac80211 pointers, device/platform data, bus operations, IRQ state, locks, core state, firmware/NVS data, addresses, role/link/rate/template bitmaps, VIF list, TX/RX accounting, aggregation buffer, work items, recovery state, scan/ROC/sched-scan state, firmware status/result pointers, configuration, links, AP power-save maps, quirks, capabilities, firmware version requirements, interface combinations, and dynamic trace/time-sync state.
- Public APIs include `wlcore_probe()`, `wlcore_remove()`, `wlcore_alloc_hw()`, `wlcore_free_hw()`, `wlcore_set_key()`, `wlcore_regdomain_config()`, and `wlcore_update_inconn_sta()`.
- Inline helpers `wlcore_set_ht_cap()` and `wlcore_set_min_fw_ver()` update capability and firmware-version fields.
- Quirk flags describe hardware/firmware behavior such as end-of-transaction requirements, TX/RX block alignment, legacy NVS, TKIP header space, AP zero session ID, and scheduled-scan limitations.

## Control Flow
This header is declarative. The core driver allocates `struct wl1271`, fills chip-family callbacks and register/partition tables, probes hardware, registers mac80211, then common modules dispatch hardware-specific operations through `wl->ops`.

State fields in `struct wl1271` drive major runtime paths. TX code consumes TX block counters, descriptors, queues, aggregation buffers, `links[]`, `last_wlvif`, quirks, and work items. RX/event/scan/ROC code consumes mailbox, firmware status, scan, and completion fields. Vendor command code uses `state`, `dev`, `mutex`, and smart-config callbacks via `hw_ops`. Recovery and PM code use flags, work items, IRQ state, and runtime configuration.

## Dependencies
- Includes `wlcore_i.h`, `event.h`, and `boot.h`, so it inherits mac80211, cfg80211, wlcore configuration, firmware, and event type dependencies.
- Depends on Linux platform-device and device APIs.
- References many wlcore-local structures declared elsewhere, including command, scan, event, RX descriptor, ACX memory map, static data, configuration, and firmware status structures.
- `struct wlcore_ops` must match wrappers in `hw_ops.h` and implementations in lower drivers.

## Integration Points
- Lower chip drivers provide `wlcore_ops`, partition tables, register tables, firmware names, and private data.
- Common wlcore modules (`main.c`, `tx.c`, RX, command, scan, event, debugfs, vendor commands, bus code) share `struct wl1271`.
- mac80211 integration is centered on `struct ieee80211_hw *hw`, wiphy registration, queue data, `vif_data_size`, `sta_data_size`, and interface-combination fields.
- Firmware interaction uses `target_mem_map`, `raw_fw_status`, `fw_status`, `tx_res_if`, mailboxes, register IDs, and interrupt trigger constants.

## Risks
- `struct wl1271` is a high-coupling shared state object. Field lifetime, locking rules, and reset ordering are critical because many modules mutate adjacent state.
- Callback table expansion requires synchronized changes in wrappers and all lower-driver operation tables; missing callbacks can cause NULL calls unless wrappers guard them.
- Firmware ABI state, register tables, and partition windows must match chip family and firmware version.
- Quirk flags alter core behavior in subtle places. Incorrect quirk assignment can change TX alignment, descriptor semantics, scan behavior, or AP session handling.
- Queue and link arrays are sized by maximum constants but runtime loops often use `wl->num_links` and `wl->num_tx_desc`; these must be initialized before use.

## Test/Build Signals
- Build signals include all wlcore modules and lower drivers compiling against `struct wlcore_ops` and `struct wl1271` field definitions.
- Probe-time signals include successful chip identification, firmware version checks, partition/register setup, mac80211 registration, and workqueue initialization.
- Runtime signals should cover TX/RX, scan, ROC, AP/STA/P2P roles, recovery, suspend/resume, key handling, vendor smart config, and per-chip quirks.

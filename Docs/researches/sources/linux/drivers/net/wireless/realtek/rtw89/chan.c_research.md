# Research: sources/linux/drivers/net/wireless/realtek/rtw89/chan.c

## Purpose

`chan.c` implements rtw89 channel creation, entity-mode recalculation, mac80211 channel-context operations, MCC/MRC scheduling, pause/proceed handling, and multi-role topology reporting. It is the central coordinator between mac80211 chanctx state, rtw89 HAL channel state, firmware MCC/MRC commands, P2P NoA/beacon behavior, PHY DIG suspension, scan aborts, and BT coexistence timing.

## Important APIs/Data Structures

- Channel derivation:
  - `rtw89_chan_create()` fills `struct rtw89_chan` from center/primary channels, band, and bandwidth.
  - Helpers derive subband, TX compensation band, primary channel index, and primary subband index.
- Entity state:
  - `rtw89_assign_entity_chan()`, `rtw89_iterate_entity_chan()`, `rtw89_config_entity_chandef()`, `rtw89_config_roc_chandef()`, and `rtw89_entity_init()` maintain `rtwdev->hal.chanctx`, `entity_map`, changes, and ROC state.
  - `rtw89_entity_recalc()` computes SCC/SMLD, MCC prepare, unhandled, or invalid entity mode from active chanctx and role counts.
  - `__rtw89_mgnt_chan_get()` maps role/link indices through entity management tables and falls back to chanctx 0.
- MLO/management role tracking:
  - `rtw89_entity_recalc_mgnt_roles()` rebuilds active role arrays and channel-context tables.
  - `rtw89_entity_recalc_mlo_dbcc_mode()` selects MLO DBCC mode from active links and optional forced hardware.
  - `rtw89_entity_check_hw()` and `rtw89_entity_force_hw()` query or force hardware placement.
- MCC/MRC:
  - `rtw89_iterate_mcc_roles()` centralizes ordered iteration of reference and auxiliary roles.
  - `rtw89_mcc_fill_all_roles()`, `rtw89_mcc_fill_config()`, and `rtw89_mcc_calc_pattern()` derive MCC role state, timing, BT slots, beacon offset, start TSF, and courtesy configuration.
  - `__mcc_fw_start()` and `__mrc_fw_start()` translate the plan into legacy MCC or BE-generation MRC firmware commands.
  - `rtw89_mcc_start()`, `rtw89_mcc_stop()`, and `rtw89_mcc_update()` control lifecycle and updates.
- Work and tracking:
  - `rtw89_chanctx_work()` starts MCC after prepare or processes queued MCC changes.
  - `rtw89_queue_chanctx_change()` and `rtw89_queue_chanctx_work()` schedule delayed work.
  - `rtw89_chanctx_track()` runs periodic MCC tracking.
  - `rtw89_mcc_detect_go_bcn()` and `rtw89_mcc_gc_detect_beacon_work()` pause MCC to detect GO beacons and declare connection loss when needed.
- Public chanctx ops:
  - `rtw89_chanctx_ops_add()`, `remove()`, `change()`, `assign_vif()`, `unassign_vif()`, and `reassign_vif()` implement mac80211 channel-context lifecycle for rtw89 links.

## Control Flow

Basic channel setup starts by converting cfg80211 channel definitions into rtw89 channel records. `rtw89_entity_init()` clears maps, initializes the active role list, resets ROC state, and installs a default chandef in chanctx 0. `rtw89_entity_recalc()` copies the registered map, counts active chanctxs and roles, derives the entity mode, refreshes every active `struct rtw89_chan`, rebuilds management role/link maps, and updates MLO DBCC mode unless the entity is paused.

The mac80211 chanctx path allocates the first free entity map bit in `rtw89_chanctx_ops_add()`, assigns a link in `rtw89_chanctx_ops_assign_vif()`, aborts scanning when necessary, adds the role to the active list, normalizes the first active channel context to index 0, calls `rtw89_set_channel()`, and resets TAS. Unassign reverses link state, removes inactive roles, rolls another chanctx down to index 0 when needed, stops MCC before channel changes, reprograms channel state, and restarts MCC if the recalculated mode still requires it.

MCC starts when entity mode enters `RTW89_ENTITY_MODE_MCC_PREPARE` and delayed work promotes it to `RTW89_ENTITY_MODE_MCC`. `rtw89_mcc_start()` aborts scans, leaves LPS, fills Wi-Fi and BT roles, chooses GO+STA or GC+STA mode, computes config and pattern, adjusts beacon filters, sends either MRC or MCC firmware commands based on chip generation, notifies listeners, starts GO NoA/TSF32 handling, suspends DIG, and stops queues for the prepare delay.

MCC updates are driven by queued change bits. Beacon offset, P2P power-save, BT slot, and TSF32 changes trigger pattern recalculation. Remote-station changes update GO MAC ID bitmaps. P2P power-save changes refresh role limits, and BT slot changes refresh BT role duration. Depending on whether plan/courtesy changed, the code either replaces the firmware schedule or sends a duration/sync-only update.

Pause/proceed is used by scan, ROC, and GC beacon-loss handling. `rtw89_chanctx_pause()` stops MCC if active and marks `entity_pause`. `rtw89_chanctx_proceed()` clears pause, calls `rtw89_set_channel()`, invokes an optional callback, restarts MCC for MCC mode, and queues follow-up chanctx work.

## Dependencies

- Includes `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, `sar.h`, and `util.h`.
- Uses cfg80211/mac80211 APIs for channel definitions, frequency conversion, interface types, P2P NoA descriptors, beacon intervals, station iteration, queue stop/wake, connection loss, and wiphy delayed work.
- Uses rtw89 firmware APIs for MCC/MRC add/start/stop/update/sync, TSF requests, beacon filter configuration, TSF32 toggling, MCC DIG, and beacon update.
- Uses rtw89 MAC/PHY/PS/coex helpers for TSF reads, channel programming, LPS exit, scan abort, DIG suspend/resume, BT request length, nullfunc probing, P2P NoA manipulation, and TAS reset.
- Relies on `rtwdev->hal`, `rtwdev->mcc`, vif link state, station MAC IDs, chanctx private cfg, and chip capability fields such as `support_chanctx_num` and `chip_gen`.

## Integration Points

- mac80211 channel-context callbacks integrate directly through the exported `rtw89_chanctx_ops_*()` functions.
- Channel programming integrates with `rtw89_set_channel()` after every significant assignment, unassignment, pause/proceed, and MCC mode transition.
- Firmware scheduling integrates through two paths: legacy MCC H2C commands and BE-generation MRC H2C commands selected by `rtw89_concurrent_via_mrc()`.
- P2P GO/GC operation integrates through beacon offset calculation, NoA renewal/append, beacon updates, beacon-filter toggling, and GC beacon-loss recovery.
- BT coexistence integrates through `rtw89_coex_query_bt_req_len()` and duration/pattern planning that can insert BT slots into MCC/MRC schedules.
- MLO/MLD support integrates through active role/link maps, MLO DBCC mode selection, and multi-role topology queries.
- Driver listeners can subscribe via `chip->chanctx_listener` callbacks for MCC start/stop notifications.

## Risks

- MCC timing math is dense and uses TU/usec conversions, signed intermediate values, role limits, BT duration, and beacon offsets. Boundary mistakes can produce negative/insufficient beacon receive windows or unstable schedules.
- `rtw89_entity_recalc()` returns `UNHANDLED` for unsupported active role counts; callers must avoid trying to program unsupported topologies.
- Chanctx swapping mutates HAL chanctx cfg indices, vif link indices, and ROC index together. Missing one of those updates would route management or ROC operations to the wrong channel.
- MCC stop selection has special scan behavior for GO roles and falls back to ref role if no active selection is found; wrong selection can stop firmware scheduling at the wrong MAC ID/slot.
- Pause state suppresses entity mode updates in `rtw89_entity_recalc()`, so stale mode must be cleared by the correct proceed path.
- Firmware path split between MCC and MRC requires matching command semantics. Replacement, sync, courtesy, bitmap updates, and duration updates differ by path.
- Beacon-loss detection intentionally pauses MCC and may report connection loss after bounded retries; false negatives in TSF update tracking can disconnect clients.

## Test/Build Signals

- Build coverage should compile both chanctx and MCC/MRC paths against firmware, mac80211, coex, PHY, and P2P helper definitions.
- SCC/SMLD tests should cover one active chanctx, one active MLD role with multiple links, assignment/unassignment, reassign with replace, and puncturing changes.
- MCC tests should cover GO+STA and GC+STA, same-band and different-band roles, BT duration present/absent, P2P NoA limits, beacon offset drift, and remote station bitmap updates.
- Pause/proceed tests should cover hardware scan, remain-on-channel, and GC beacon-loss recovery while MCC is active.
- Runtime warning/log signals include invalid channel warnings, unhandled entity weights/topologies, MCC/MRC H2C failures, failed TSF requests, failed MCC updates, and connection-loss events after probe/beacon retries.

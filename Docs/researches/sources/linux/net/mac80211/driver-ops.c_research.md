# Research: sources/linux/net/mac80211/driver-ops.c

## Purpose
`driver-ops.c` contains non-inline mac80211 driver-operation wrappers. These wrappers enforce context and state invariants, emit tracepoints, call low-level driver callbacks, and maintain mac80211 bookkeeping that cannot live cleanly in header inlines.

## Important APIs/Data Structures
Functions include `drv_start()`, `drv_stop()`, `drv_add_interface()`, `drv_change_interface()`, `drv_remove_interface()`, `drv_sta_state()`, `drv_sta_set_txpwr()`, `drv_link_sta_rc_update()`, `drv_conf_tx()`, TSF wrappers, channel-context assign/unassign/switch wrappers, `drv_ampdu_action()`, `drv_link_info_changed()`, `drv_set_key()`, `drv_change_vif_links()`, and `drv_change_sta_links()`. They operate on `struct ieee80211_local`, `struct ieee80211_sub_if_data`, `struct sta_info`, `struct ieee80211_chanctx`, and driver `local->ops`.

## Control Flow
Most wrappers assert sleepable wiphy-locked context, validate that the VIF is in the driver, trace entry, invoke an optional or required callback, trace the result, then update mac80211 state. Interface add marks `IEEE80211_SDATA_IN_DRIVER` and adds driver debugfs entries only after successful driver add. Interface remove clears that flag and recreates debugfs without driver-owned entries before calling remove. Station-state fallback maps AUTH-to-ASSOC to `drv_sta_add()` and reverse transition to `drv_sta_remove()` when the driver lacks `sta_state`.

## Dependencies
This file depends on `driver-ops.h`, trace definitions, debugfs station/netdev helpers, wiphy lockdep, tasklet synchronization, FIPS checks for key installation, and channel-context driver-present bookkeeping.

## Integration Points
Nearly all mac80211 control paths call these wrappers rather than direct driver callbacks. Debugfs integration is explicit for VIF and station link changes. Channel management relies on the wrappers to update `ctx->driver_present` after switch operations. Key management uses `drv_set_key()` and respects `fips_enabled`.

## Risks
Wrapper ordering is important: setting `local->started` before `ops->start()` allows RX frames only after a memory barrier, and clearing it after tasklet synchronization prevents races. Debugfs recreation during remove/change-link paths can drop driver files if the follow-up add path is skipped during reconfig/resume. Channel-context switch validation relies on driver-present flags and switch mode semantics; mistakes can desynchronize mac80211 from driver state.

## Test/Build Signals
Build should include drivers with and without optional callbacks such as `sta_state`, `link_info_changed`, `switch_vif_chanctx`, and MLO link-change callbacks. Runtime signals include tracepoint coverage, no WARNs from invalid interface types or inactive links, correct debugfs driver-file lifecycle, and correct `ctx->driver_present` transitions after channel switches.

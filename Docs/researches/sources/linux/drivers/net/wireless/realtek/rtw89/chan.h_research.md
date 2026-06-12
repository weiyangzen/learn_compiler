# Research: sources/linux/drivers/net/wireless/realtek/rtw89/chan.h

## Purpose

`chan.h` declares the rtw89 channel context, multi-role, and MCC control interface. It exposes timing constants for MCC scheduling, enums that classify multi-role topology, pause/proceed parameter structures, entity state accessors, channel-context management APIs, MCC helper work items, and mac80211 chanctx operation entry points.

## Important APIs/Data Structures

- MCC timing constants define prepare delay, normal work delay, long/short trigger times, early beacon TX/RX margins, minimum beacon receive windows, default beacon offset, switch-channel time, probe timeout/count, and default courtesy settings.
- `enum rtw89_mr_wtype`, `enum rtw89_mr_wmode`, and `enum rtw89_mr_ctxtype` classify active multi-role topology by MLD/non-MLD shape, AP/client mix, and band context mix.
- `struct rtw89_mr_chanctx_info` packages those three classifications for query callers.
- `enum rtw89_chanctx_pause_reasons` names pause triggers: hardware scan, remain-on-channel, and group-client beacon loss.
- `struct rtw89_chanctx_pause_parm` carries the triggering link and pause reason.
- `struct rtw89_chanctx_cb_parm` lets callers run a callback between `rtw89_set_channel()` and entity restart when proceeding from pause.
- `struct rtw89_entity_weight` counts registered chanctxs, active chanctxs, and active roles for mode recalculation.
- Inline helpers `rtw89_get_entity_state()`, `rtw89_set_entity_state()`, `rtw89_get_entity_mode()`, and `rtw89_set_entity_mode()` wrap `READ_ONCE`/`WRITE_ONCE` access to `rtwdev->hal`.
- Public APIs cover channel creation/configuration, entity init/recalc/check/force, management-channel lookup, chanctx work queueing/tracking/pause/proceed, MCC role-link discovery and beacon detection, and mac80211 chanctx add/remove/change/assign/unassign/reassign.

## Control Flow

The header describes the high-level channel flow used by `chan.c`:

1. Channel definitions are converted into `struct rtw89_chan` through `rtw89_chan_create()` or `rtw89_config_entity_chandef()`.
2. Entity state is initialized with `rtw89_entity_init()` and recalculated with `rtw89_entity_recalc()` when registered or assigned chanctxs change.
3. If recalculation enters MCC prepare or MCC mode, deferred work is queued through `rtw89_queue_chanctx_work()` or `rtw89_queue_chanctx_change()`.
4. Long-running channel context operation can be paused with a reason and later resumed through `rtw89_chanctx_proceed()`, optionally invoking a caller callback after channel programming.
5. mac80211 channel context operations enter through the `rtw89_chanctx_ops_*()` functions.

## Dependencies

- Includes `core.h`, which supplies the rtw89 device, HAL, channel, vif link, entity mode, phy index, channel context, and MCC-related types.
- Uses kernel/mac80211 types such as `struct wiphy`, `struct wiphy_work`, `struct cfg80211_chan_def`, and `struct ieee80211_chanctx_conf`.
- Uses synchronization/visibility macros `READ_ONCE()` and `WRITE_ONCE()`.
- Constants reference rtw89 core limits such as `NUM_OF_RTW89_MCC_ROLES`, `NUM_OF_RTW89_CHANCTX`, `RTW89_PHY_NUM`, and MLD link limits.

## Integration Points

- mac80211 channel context callbacks are expected to delegate to the declared `rtw89_chanctx_ops_*()` functions.
- Firmware/MAC/PHY channel programming paths call entity and management-channel helpers to decide active channels and roles.
- MCC work items integrate with wiphy delayed work (`rtw89_chanctx_work()`, `rtw89_mcc_prepare_done_work()`, `rtw89_mcc_gc_detect_beacon_work()`).
- Scan, remain-on-channel, P2P, MLO/MLD, and coexistence code use pause/proceed, MCC link discovery, and multi-role classification.

## Risks

- MCC timing constants encode hardware/firmware scheduling assumptions. Small changes can break beacon receive windows, GO NoA timing, or BT coexistence slots.
- Entity mode and active-state accessors rely on atomic visibility but do not themselves provide locking; callers must still hold the expected wiphy lock where required.
- `rtw89_mgnt_chan_get()` defaults to chanctx 0 when no mapping exists, which preserves legacy behavior but can hide missing management-role state unless callers use the nullable variant.
- Pause/proceed callbacks run in a narrow ordering window; incorrect callback assumptions can race with entity restart.
- Multi-role classification enums have explicit `UNKNOWN` results for unsupported topology, so callers must handle unsupported role/band combinations.

## Test/Build Signals

- Build coverage verifies declarations against `chan.c` and core type definitions.
- Runtime signals include correct mac80211 chanctx assignment/reassignment, SCC/SMLD vs MCC mode transitions, deferred work scheduling, and pause/proceed behavior during scan/ROC/beacon-loss flows.
- MCC behavior should be tested with GO+STA, GC+STA, BT coexistence, P2P NoA, beacon-loss detection, and MLD/non-MLD combinations.
- There are no standalone tests in this header; failures typically appear as warnings from entity recalculation, MCC start/update failures, broken channel switch behavior, or connection loss.

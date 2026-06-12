# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_drv_beacon.c

## Purpose

`htc_drv_beacon.c` implements beacon queue configuration, beacon timer programming, SWBA event handling, buffered broadcast/multicast delivery, beacon frame transmission, beacon slot assignment, TSF adjustment, and CSA completion for ath9k_htc.

## Important APIs/Data Structures

- `ath9k_htc_beaconq_config` configures the hardware beacon TX queue by opmode.
- `ath9k_htc_beacon_init`, STA/AP/adhoc config helpers, and `ath9k_htc_beacon_config` program beacon timers and interrupts.
- `ath9k_htc_swba` handles software beacon alert events and sends buffered frames plus the beacon.
- `ath9k_htc_send_buffered` drains mac80211 buffered BC/MC frames via HTC TX slots.
- `ath9k_htc_send_beacon` obtains a fresh mac80211 beacon, applies TSF/sequence updates, prepends `tx_beacon_header`, and sends through HTC.
- `ath9k_htc_assign_bslot`, `ath9k_htc_remove_bslot`, and `ath9k_htc_set_tsfadjust` manage multi-beacon slots.
- `ath9k_htc_csa_is_finished` finalizes channel switch announcements.

## Control Flow

Beacon configuration validates whether the requested VIF is allowed to set beacon parameters, updates `cur_beacon_conf`, and dispatches by interface type. AP/mesh/adhoc setup initializes beacon queue/timers; STA setup programs beacon-miss timers. On SWBA, the driver checks pending beacon state, detects stuck beaconing, chooses a slot from TSF modulo interval, sends buffered frames for that slot, then sends the beacon frame.

## Dependencies

The file depends on `htc.h`, mac80211 beacon APIs (`ieee80211_beacon_get`, buffered BC retrieval, CSA helpers), ath9k common beacon helpers, WMI interrupt commands, HTC send/TX slot helpers, ath9k hardware queue/timer functions, spinlocks, and common debug logging.

## Integration Points

WMI SWBA events call `ath9k_htc_swba`. mac80211 BSS changes call `ath9k_htc_beacon_config` and slot helpers. TX code provides `ath9k_htc_tx_get_slot`, `ath9k_htc_tx_start`, and queue accounting. Fatal work is queued when beacons appear stuck.

## Risks

Beacon slot assignment assumes a free slot exists and then writes `bslot[avp->bslot]`; without earlier capacity enforcement this can use an uninitialized or stale slot. Beacon and buffered-frame paths hold `beacon_lock` while interacting with mac80211/HTC operations, so lock ordering matters. Stuck beacon detection queues reset work after repeated pending SWBA events. Multi-AP beacon interval changes are intentionally rejected.

## Test/Build Signals

Runtime signals include configured beacon queue properties, WMI interrupt enable/disable success, SWBA events selecting expected slots, CAB frames transmitted, beacon miss/stuck counters remaining low, CSA completion firing at countdown end, and AP/mesh/adhoc/STA mode-specific beacon behavior.

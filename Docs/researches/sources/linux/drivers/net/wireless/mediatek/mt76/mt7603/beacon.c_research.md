# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/beacon.c

## Purpose
This file manages MT7603 beacon and CAB queue programming around pre-TBTT interrupts. It refreshes beacon frames, drains buffered broadcast/multicast frames, handles CSA completion checks, and programs the hardware beacon timer.

## Important APIs/Data Structures
- `struct beacon_bc_data` collects buffered broadcast/multicast SKBs and per-interface tail/count state.
- `mt7603_pre_tbtt_tasklet()` is the pre-TBTT bottom-half handler.
- `mt7603_beacon_set_timer()` enables or disables per-interface beaconing and programs TBTT/PRE_TBTT registers.
- `mt7603_update_beacon_iter()` pulls fresh beacons from mac80211 and queues them to `MT_TXQ_BEACON`.
- `mt7603_add_buffered_bc()` collects CAB frames from mac80211.

## Control Flow
The IRQ handler schedules `mt7603_pre_tbtt_tasklet()` on pre-TBTT. The tasklet flushes old CAB/beacon packets, updates stuck-beacon counters, iterates active interfaces to queue current beacon SKBs, checks CSA state, collects buffered multicast frames, queues CAB frames, writes CAB counts, and starts hardware CAB release. Timer setup toggles interrupt masks and LPON/ARB registers based on the active beacon mask.

## Dependencies
The implementation depends on mac80211 beacon/CAB APIs, mt76 queue helpers, mt7603 register definitions, IRQ mask helpers, tasklets, and `dev->ps_lock` for coordination with power-save queue manipulation.

## Integration Points
`core.c` schedules the tasklet from MAC IRQ3. `main.c` calls `mt7603_beacon_set_timer()` from BSS changes and channel switching. `mac.c` watchdog logic observes `dev->beacon_check` for stuck beacon recovery.

## Risks
Beacon handling runs in atomic context and interacts with queue locks, so lock ordering matters. FQCR polling failures force watchdog counters. Incorrect beacon masks or timer disable logic can stop AP beaconing or miss CSA completion.

## Test/Build Signals
Runtime signals include AP beacons at the configured interval, buffered multicast delivery after DTIM, CSA completion callbacks, no beacon-stuck resets under normal traffic, and MAC IRQ3 firing only when beaconing is active.

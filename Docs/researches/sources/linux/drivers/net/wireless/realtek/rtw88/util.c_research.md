# Research: sources/linux/drivers/net/wireless/realtek/rtw88/util.c

## Purpose
This file provides common rtw88 utility helpers for register polling, LTE coexistence register access, register restoration, descriptor-rate to MCS/NSS conversion, and safe non-atomic iteration over mac80211 stations and interfaces.

## Important APIs/Data Structures
- `check_hw_ready()` polls a masked register field until it reaches a target.
- `ltecoex_read_reg()` and `ltecoex_reg_write()` access LTE coexistence registers through chip-specific control/data addresses.
- `rtw_restore_reg()` writes backed-up registers of length 1, 2, or 4 bytes.
- `rtw_desc_to_mcsrate()` maps descriptor rate IDs to MCS and NSS outputs.
- `rtw_iterate_stas()` and `rtw_iterate_vifs()` collect atomic mac80211 iteration results into temporary lists and invoke callbacks under `rtwdev->mutex`.

## Control Flow
Polling loops up to 1000 iterations with 10 microsecond delay. LTE coexistence helpers first wait for controller readiness, then issue read/write commands. Iteration helpers assert `rtwdev->mutex`, collect station/vif pointers with atomic mac80211 iterators into allocated list entries, then walk and free the list while calling the supplied non-atomic callback.

## Dependencies
The file depends on `main.h`, `util.h`, `reg.h`, mac80211 station/interface iteration APIs, Linux list allocation, rtw88 register accessors, chip `ltecoex_addr`, and descriptor rate constants.

## Integration Points
Hardware command code uses `check_hw_ready()` for CAM/pattern/register polling. Coexistence code uses LTE register helpers. Power/calibration code uses register restore. RX status uses `rtw_desc_to_mcsrate()`. WoW and other management paths use station/vif iterators when they need mutex-protected non-atomic callbacks.

## Risks
The iteration helpers store mac80211 pointers after atomic collection and rely on `rtwdev->mutex` to prevent removal; callers must hold it. Allocation failures during collection silently skip entries. `rtw_desc_to_mcsrate()` leaves outputs unchanged for legacy rates, so callers must initialize them appropriately.

## Test/Build Signals
Signals include register polling succeeding before timeout, LTE coexistence reads/writes returning true, correct MCS/NSS reporting in RX status, and lockdep confirming `rtwdev->mutex` is held for non-atomic iterators.

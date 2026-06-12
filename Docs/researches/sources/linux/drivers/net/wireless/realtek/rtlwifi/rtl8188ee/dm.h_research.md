# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.h

## Purpose
`dm.h` declares the RTL8188EE dynamic-management interface and defines the register aliases, thresholds, antenna constants, state enums, and small state structures consumed mainly by `dm.c`. It is the contract between the rtl8188ee runtime-tuning implementation and the rest of the device driver.

## Important APIs and Data Structures
- Public functions: `rtl88e_dm_init()`, `rtl88e_dm_watchdog()`, `rtl88e_dm_write_dig()`, `rtl88e_dm_init_edca_turbo()`, `rtl88e_dm_check_txpower_tracking()`, `rtl88e_dm_init_rate_adaptive_mask()`, `rtl88e_dm_txpower_track_adjust()`, `rtl88e_dm_set_tx_ant_by_tx_info()`, `rtl88e_dm_ant_sel_statistics()`, and `rtl88e_dm_fast_antenna_training_callback()`.
- Register aliases cover RF, BB page 8/A/B/C/D/E, and MAC registers used by DIG, false-alarm counters, antenna-diversity, IQK, EDCA, and TX power tracking.
- Key thresholds include DIG false-alarm bounds, TX near-field thresholds, OFDM/CCK swing-table lengths, and rate-adaptive RSSI states.
- `struct swat_t` stores software antenna-try state, while enums describe FAT state, DIG operations, CCA/RF states, software antenna choices, and power-tracking method (`BBSWING` or `TXAGC`).

## Control Flow
- This header has no executable control flow, but its constants drive several branches in `dm.c`: antenna-diversity setup, watchdog DIG thresholds, thermal swing adjustment, and rate-adaptive state transitions.
- Public prototypes allow hardware init, watchdog code, descriptor TX setup, and RX statistics collection to reach the DM implementation.

## Dependencies
- Requires core rtlwifi/mac80211 types through included translation units: `struct ieee80211_hw`, `struct timer_list`, and fixed-width integer aliases.
- Register values correspond to RTL8188EE BB/RF/MAC definitions and must remain consistent with `reg.h`, `def.h`, `phy.h`, and descriptor helpers.

## Integration Points
- Included by `dm.c`, `hw.c`, and `phy.c`.
- Antenna constants (`MAIN_ANT`, `AUX_ANT`, CG_TRX/CGCS encodings) bridge EFUSE antenna-diversity type from hardware parsing to descriptor and BB register programming.
- Power-tracking constants feed both DM thermal logic and PHY TX-power recalculation.

## Risks
- Header guard names and some comments still reference older RTL92CE/RTL8723 naming patterns, which can confuse maintenance even though the symbols target RTL8188EE.
- Register aliases duplicate values from other hardware references; drift against `reg.h` or vendor tables would create hard-to-debug register programming bugs.
- Threshold constants are hardware-policy values, not self-validating; changing them requires RF performance testing.

## Test/Build Signals
- Build checks should catch missing declarations for mac80211 and timer types when include ordering changes.
- Runtime validation is indirect: successful DIG, TX power tracking, and antenna-diversity behavior from `dm.c` confirms these constants are coherent.

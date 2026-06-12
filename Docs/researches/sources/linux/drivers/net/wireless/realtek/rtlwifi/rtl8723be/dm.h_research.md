# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.h

## Purpose
This header defines RTL8723BE dynamic-management constants, register aliases, thresholds, enums, state bit masks, helper macros, and the public DM function declarations consumed by the hardware, PHY, and TRX layers.

## Important APIs/data structures
- Antenna constants define main/aux path IDs and board-specific antenna-diversity interpretations.
- Register aliases cover RF, BB, and MAC pages used by DIG, false-alarm sampling, IQK/TXAGC, EDCA, antenna training, and CFO tracking.
- Thresholds include DIG false-alarm bounds, bandwidth switch thresholds, RSSI path-selection values, dynamic ATC/CFO thresholds, near-field TX power thresholds, and TX power tracking limits.
- Enums include `dm_1r_cca_e`, `dm_rf_e`, `dm_sw_ant_switch_e`, and `pwr_track_control_method`.
- `GET_UNDECORATED_AVERAGE_RSSI` abstracts RSSI selection for adhoc versus normal station modes.
- Public prototypes include DM init/watchdog, DIG write, TX power tracking, RA mask init, TX power adjustment, and antenna-selection hooks.

## Control flow
The header has no runtime control flow. It encodes the register and threshold vocabulary used by `dm.c` and related modules.

## Dependencies
It depends on kernel bit macros, `BIT_OFFSET_LEN_MASK_32`, `NL80211_IFTYPE_ADHOC`, and rtlwifi private structures referenced by the RSSI macro. It assumes including translation units already provide the relevant rtlwifi and mac80211 types.

## Integration points
`dm.c` consumes nearly all register aliases and thresholds. `trx.c` can use antenna-selection declarations to annotate transmit descriptors and update antenna statistics. `phy.c` and `hw.c` depend on exported DM routines for scan interaction, initialization, and TX power tracking.

## Risks
Register aliases are raw hardware addresses; a wrong value can affect unrelated baseband/MAC state. Some declarations for antenna training are not implemented in the assigned `dm.c`, so their definitions must come from another RTL8723BE source file or stale prototypes would cause link failures if referenced. The RSSI macro casts generic private pointers and is sensitive to structure layout expectations.

## Test/build signals
Compilation verifies that declarations match definitions used by linked objects. Runtime validation comes from DM watchdog behavior, correct DIG/false-alarm register access, working rate adaptation, and successful antenna/TX-power integration if those optional hooks are used.

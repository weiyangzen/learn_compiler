# Research: sources/linux/drivers/net/wireless/ath/ath9k/calib.h

## Purpose
`calib.h` declares ath9k calibration data structures, INI array helpers, per-calibration list management macros, noise-floor history constants, PA calibration state, and public calibration function prototypes.

## Important APIs/Data Structures
- `struct ar5416IniArray` and macros `STATIC_INI_ARRAY()`, `INIT_INI_ARRAY()`, and `INI_RA()` describe register initialization tables.
- `INIT_CAL()` and `INSERT_CAL()` initialize and link circular calibration lists.
- `enum ath9k_cal_state` tracks inactive, waiting, running, and done states.
- `struct ath9k_percal_data` stores calibration type, sample counts, and collect/postprocess callbacks.
- `struct ath9k_cal_list` links calibration descriptors and runtime state.
- `struct ath9k_nfcal_hist` and constants `NUM_NF_READINGS`, `ATH9K_NF_CAL_HIST_MAX`, and `AR_PHY_CCA_FILTERWINDOW_LENGTH` define NF history storage.
- `struct ath9k_pacal_info` tracks PA calibration skip behavior.

## Control Flow
- Header macros provide inline control for constructing circular calibration lists and addressing flattened INI tables.
- Function prototypes expose NF start/load/get, history initialization, beacon-stuck NF calibration, channel noise derivation, and calibration reset.

## Dependencies
- Includes `hw.h` for `struct ath_hw`, `struct ath9k_channel`, and hardware constants.
- Implementations are in `calib.c` and hardware-family calibration files outside the listed subset.

## Integration Points
- Used by hardware attach/reset code to register and run per-calibration routines.
- NF structures are embedded in per-channel calibration data and consumed by debug and spectral code.
- INI macros support chipset register table setup in hardware initialization code.

## Risks
- Circular-list macros assume correct initialization and can create invalid loops if reused incorrectly.
- INI array casts rely on table shape matching `ia_columns`.
- NF history constants affect filtering latency and calibration responsiveness across all chains.
- Callback signatures in `ath9k_percal_data` are a cross-file ABI.

## Test/Build Signals
- Compile-time validation comes from hardware calibration users and INI table shape checks in users.
- Runtime signals are calibration completion state, valid NF readings, and stable reset behavior.

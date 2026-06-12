# Research: sources/linux/drivers/net/wireless/ath/carl9170/phy.c

## Purpose

`phy.c` implements CARL9170 PHY/RF initialization, channel changes, EEPROM-driven analog calibration, RF bank programming, power calibration, regulatory CTL clipping, heavy-clip handling, delta-slope frequency parameters, and noise-floor sampling.

## Important APIs and data structures

- Public APIs: `carl9170_set_channel()` and `carl9170_get_noisefloor()`.
- Initialization tables: `struct carl9170_phy_init ar5416_phy_init[]` and `struct carl9170_rf_initvals carl9170_rf_initval[]`.
- Calibration helpers: `carl9170_init_phy_from_eeprom()`, `carl9170_init_power_cal()`, `carl9170_set_freq_cal_data()`, `carl9170_set_power_cal()`, and `carl9170_calc_ctl()`.
- Frequency helpers: `enum carl9170_bw`, `struct carl9170_phy_freq_entry`, `carl9170_get_hw_dyn_params()`, and interpolation helpers.
- RF helpers: `carl9170_init_rf_banks_0_7()` and `carl9170_init_rf_bank4_pwr()`.

## Control flow

`carl9170_set_channel()` translates the cfg80211 channel type to internal bandwidth, resets BB/ADDA, initializes PHY registers for the selected band/bandwidth, overlays EEPROM modal values, initializes RF banks, sends `CARL9170_CMD_FREQ_START`, programs heavy-clip defaults and RF bank 4 channel selection, sets HT/turbo mode bits, writes per-chain calibration data, calculates target powers and CTL limits, updates MAC TPC, then sends `CARL9170_CMD_RF_INIT` with frequency and delta-slope parameters. Firmware RF init failures increment channel-failure counters, retry recursively up to a threshold, and eventually request a higher-level restart.

Power calibration flow interpolates EEPROM target power tables and calibration piers around the requested frequency, fills driver power arrays, applies CTL edge limits for FCC-style groups, adjusts heavy-clip values, and finally lets MAC TPC consume the calibrated result. Noise-floor flow reads four CCA registers, sign-extends min-power fields, stores `ar->noise[]`, and updates the current channel survey.

## Dependencies

- Internal headers: `carl9170.h`, `cmd.h`, and `phy.h`.
- EEPROM layout from `eeprom.h` through `struct ar9170`.
- Register and bitfield macros from `hw.h` and `phy.h`.
- Firmware command ABI from `fwcmd.h` for `CARL9170_CMD_FREQ_START` and `CARL9170_CMD_RF_INIT`.
- Regulatory helper `ath_regd_get_band_ctl()` via driver common state.

## Integration points

- `main.c` calls `carl9170_set_channel()` on `IEEE80211_CONF_CHANGE_CHANNEL` and `carl9170_get_noisefloor()` for survey/stat work.
- `debug.c` exposes `carl9170_get_noisefloor()` via the `phy_noise` file and can trigger PHY reinitialization through the `bug` file.
- `mac.c` is called from `carl9170_set_channel()` to program MAC transmit power control after PHY power arrays are updated.
- Channel table indexes in `main.c` must match `carl9170_phy_freq_params[]`.

## Risks

- The large static PHY/RF tables encode hardware-tuned values. Accidental edits can break radio operation without compile-time errors.
- EEPROM calibration tables are trusted for interpolation; missing sentinels, bad pier ordering, or invalid adjacent entries can corrupt power and PDADC tables.
- Channel `hw_value` synchronization with `main.c` is guarded only by `BUG_ON()`/`WARN_ON()` at runtime.
- Recursive channel retry after RF init failure must remain bounded by `ar->chan_fail`; otherwise repeated firmware failures could loop deeply.
- Regulatory CTL handling currently skips non-FCC groups and contains TODOs about differences from original OTUS logic.

## Test and build signals

- Runtime signals include successful channel changes across 2.4 GHz, 5 GHz, HT20, HT40 plus/minus, stable noise-floor readings, valid survey noise, and no repeated `channel change failed` messages.
- Power tests should verify configured power-level clamping and EEPROM/regulatory CTL clipping across representative channels.
- Build coverage should catch missing PHY macros, but functional validation requires hardware or hardware-level simulation.

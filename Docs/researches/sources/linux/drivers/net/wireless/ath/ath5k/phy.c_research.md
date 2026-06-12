# Research: sources/linux/drivers/net/wireless/ath/ath5k/phy.c

## Purpose

`phy.c` implements the ath5k low-level PHY and RF control path. It handles radio revision probing, channel validation and programming, RF bank setup, RF gain optimization, PHY activation/disable, AGC/noise-floor/IQ calibration, spur mitigation, antenna selection, and transmit-power table programming. The file is the reset-time and runtime bridge between generic ath5k hardware state in `struct ath5k_hw` and the baseband/RF register map exposed by `reg.h`.

The code explicitly supports multiple Atheros generations and radio chips: AR5210, AR5211, AR5212, RF5110, RF5111, RF5112, RF2413, RF2316, RF2317, RF2425, and RF5413. Many branches exist because older chips lack later QAM/IQ, RF-bank, or power-table mechanisms.

## Important APIs/Data Structures

Public or cross-file entry points in this file include:

- `ath5k_hw_radio_revision()`: selects 2 GHz or 5 GHz radio access and reads a bit-swapped radio revision.
- `ath5k_channel_ok()`: validates channel frequency against `ah->ah_capabilities.cap_range`.
- `ath5k_hw_chan_has_spur_noise()`: classifies channels that need spur-noise attention based on reference clock alignment.
- `ath5k_hw_phy_disable()`: writes `AR5K_PHY_ACT_DISABLE`.
- `ath5k_hw_rfgain_opt_init()`: initializes RF gain calibration state for RF5111/RF5112.
- `ath5k_hw_gainf_calibrate()`: evaluates PAPD gain feedback and requests RF gain changes.
- `ath5k_hw_init_nfcal_hist()`, `ath5k_hw_update_noise_floor()`: manage noise-floor calibration history and hardware loading.
- `ath5k_hw_phy_calibrate()`: performs periodic calibration work after initialization.
- `ath5k_hw_set_antenna_switch()`, `ath5k_hw_set_antenna_mode()`: program antenna switch tables and STA antenna behavior.
- `ath5k_hw_set_txpower_limit()`: re-applies transmit power for the current channel.
- `ath5k_hw_phy_init()`: main reset-time PHY initialization and fast-channel-change routine.

Key data structures and state used through `struct ath5k_hw`:

- `ah_current_channel`, `ah_bwmode`, `ah_version`, `ah_radio`, `ah_mac_srev`, `ah_phy_revision`, and radio revision fields drive per-chip control flow.
- `ah_rf_banks`, `ah_rf_banks_size`, `ah_rf_regs_count`, and `ah_offset[]` hold mutable RF-bank images before they are written to `AR5K_RF_BUFFER*` registers.
- `ah_gain` tracks RF gain calibration state, current/target gain, thresholds, and correction values.
- `ah_nfcal_hist` stores recent measured noise floors; the median is loaded back into `AR5K_PHY_NF`.
- `ah_txpower` stores generated PCDAC/PDADC tables, per-rate power indexes, requested/current power, min/max power, and power table offsets.
- `ah_ant_mode`, `ah_def_ant`, `ah_tx_ant`, and `ah_ant_ctl` drive default antenna, fast diversity, and EEPROM-derived switch-table programming.
- `struct ath5k_eeprom_info` data under `ah->ah_capabilities.cap_eeprom` supplies OB/DB bias values, PD gain curves, target powers, CTL edge limits, spur channels, and noise-floor thresholds.

Important local helpers include RF-buffer bitfield accessor `ath5k_hw_rfb_op()`, per-radio channel writers (`ath5k_hw_rf5110_channel()`, `ath5k_hw_rf5111_channel()`, `ath5k_hw_rf5112_channel()`, `ath5k_hw_rf2425_channel()`), power interpolation/table builders, and spur-filter mask generation.

## Control Flow

Normal PHY reset flows through `ath5k_hw_phy_init()`. It first rejects fast switching when modulation mode changes, optionally obtains RF bus grant for fast switching, then programs transmit power before RF-buffer writes because RF power curve indices influence RF setup. AR5212 OFDM channels receive delta-slope OFDM timing, and newer AR5424-or-later chips may receive spur mitigation setup.

For a fast channel switch, the function requests RF bus access, changes only synthesizer/channel programming, waits for the synth, releases the bus, starts noise-floor calibration, and returns. For a full initialization, AR5211+ chips receive RF gain tables and RF bank setup, optional RF5111 11b mode toggling, channel programming, PHY activation, synth wait, ADC readiness polling, AGC and noise-floor calibration start, optional IQ calibration start, AGC completion wait, and antenna-mode restoration. AR5210 follows a reduced path using initvals, PHY disable/enable, and the RF5110 calibration path.

Channel setup is split by radio chip. `ath5k_hw_channel()` first checks hardware frequency bounds via `ath5k_channel_ok()`, dispatches to RF5110/RF5111/RF2425/RF5112-style channel writers, applies channel-14 Japan CCK transmit control, and records `ah_current_channel`.

Calibration is layered. `ath5k_hw_phy_calibrate()` delegates RF5110 to a full calibration routine that disables beacons and RX/TX, temporarily alters PHY signal/agc/saturation registers, runs AGC calibration, restores state, and re-enables traffic. RF5111+ uses `ath5k_hw_rf511x_iq_calibrate()` when IQ results are ready, optionally schedules PAPD gain probing on full calibrations, and updates noise floor unless an NF calibration is already marked active. Noise-floor calibration reads measured NF, compares against EEPROM threshold, stores it in a ring history, uses the median, writes it to hardware in half-dBm units, restarts NF calibration, and updates `ah_noise_floor`.

RF gain optimization is a state machine around `ah_gain.g_state`. It starts active, schedules a PAPD probe, waits until `AR5K_PHY_PAPD_PROBE_TX_NEXT` clears, reads gain feedback, applies CCK and RF5112A corrections, validates detector window, adjusts the gain ladder, and changes state to `AR5K_RFGAIN_NEED_CHANGE` or back to active.

Transmit power setup starts in `ath5k_hw_txpower()`. The code selects PCDAC/PDADC table type by radio, rebuilds the channel power table when channel or mode changes, writes it to hardware, applies CTL edge limits, interpolates per-rate target powers, converts requested power to per-rate table indexes, writes rate power registers, and optionally enables TPC-style max power handling.

## Dependencies

The file includes Linux helpers for delays, allocation, sorting, and unaligned little-endian loads. It directly depends on ath5k-local headers `ath5k.h`, `reg.h`, `rfbuffer.h`, `rfgain.h`, and `../regd.h`.

Within the listed files, the closest dependency is `reg.h`: nearly every operation writes or reads `AR5K_PHY_*`, `AR5K_RF_BUFFER*`, `AR5K_TXCFG`, `AR5K_STA_ID1`, `AR5K_TXPOWER_*`, `AR5K_TPC`, and related bit masks. `phy.c` also depends on register access macros and field helpers such as `AR5K_REG_WRITE_BITS`, `AR5K_REG_ENABLE_BITS`, `AR5K_REG_DISABLE_BITS`, `AR5K_REG_SM`, and `AR5K_REG_MS`.

The code uses IEEE/mac80211 channel metadata (`struct ieee80211_channel`, `enum nl80211_band`) and regulatory helpers for CTL mode selection. EEPROM-derived calibration and power data are assumed to have been parsed before PHY initialization.

## Integration Points

`ath5k_hw_phy_init()` is called from the hardware reset path and assumes the PHY is already in warm reset. `ath5k_hw_phy_calibrate()` is the periodic calibration entry point used after the radio is running. `ath5k_hw_set_txpower_limit()` allows driver/user-requested power changes while the current channel is active. Antenna APIs are used by reset and configuration paths to restore or change operating mode.

The file integrates tightly with EEPROM initialization, because RF banks, OB/DB settings, antenna switch tables, noise thresholds, spur channels, PD gain curves, CTL edge powers, and target rate powers all come from `ah->ah_capabilities.cap_eeprom`. It also integrates with the regulatory layer through `ath5k_hw_regulatory()` and `ath_regd_get_band_ctl()`.

The PHY channel and power setup must remain synchronized with MAC/QCU setup elsewhere: channel mode affects supported rates and IFS timing, and power table setup must happen before RF bank programming for some chips.

## Risks

Hardware-specific register programming dominates the file. Small changes to masks, shifts, calibration order, or timing delays can cause silent radio failure, poor sensitivity, distorted spectral masks, excessive transmit power, or calibration timeouts.

Several branches explicitly rely on undocumented or reverse-engineered behavior. The comments note uncertainty around spur handling, RF buffer controls, channel formulas, turbo/half/quarter-rate support, TPC, antenna behavior, and RF detector details. These areas are high risk for refactoring.

Power table generation has many boundary-sensitive interpolations and extrapolations. Incorrect EEPROM pier counts, invalid PD gain mappings, or off-by-one table boundaries can corrupt PCDAC/PDADC writes. The code also mutates and caches `ah_txpower`, so channel-change detection and requested-power preservation are important.

Noise-floor and IQ calibration paths must tolerate incomplete hardware results. The file treats missing IQ data as normal under low traffic, while AGC timeout is logged but does not always abort initialization. Tests that only compile will not catch many runtime RF regressions.

## Test/Build Signals

Useful build signal is successful compilation of the ath5k driver with this file and `reg.h`, especially with warnings enabled, because many macros encode register field widths and chip-specific constants.

Runtime signals include successful hardware reset through `ath5k_hw_phy_init()`, no "gain calibration timeout" or "calibration timeout" messages, stable noise-floor debug output, successful channel changes including fast changes, correct channel-14 CCK setting behavior, and sane transmit-power/current-power values after `ath5k_hw_set_txpower_limit()`.

Hardware validation should cover at least AR5210/RF5110 and AR5212-era RF5111/RF5112/newer PDADC radios, 2 GHz and 5 GHz bands, 11b/11g/11a modes, channel changes, antenna fixed/default modes, and transmit power changes. Compilation alone cannot validate register sequencing, RF gain feedback, noise-floor behavior, or power spectral compliance.

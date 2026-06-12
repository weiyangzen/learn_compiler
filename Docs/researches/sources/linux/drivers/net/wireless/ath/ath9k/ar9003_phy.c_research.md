# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_phy.c

## Purpose
`ar9003_phy.c` provides AR9003 PHY operations for ath9k. It handles RF channel programming, spur mitigation, PLL control, baseband initialization, INI programming, chain masks, RF mode and delta-slope setup, ANI control, noise-floor reads, radar/spectral scan controls, antenna diversity, fast channel changes, TX99 test mode, rate transmit-power table initialization, and baseband watchdog recovery.

## Important APIs/Data Structures
- The central integration function is `ar9003_hw_attach_phy_ops`, which installs function pointers into `struct ath_hw_private_ops` and `struct ath_hw_ops`.
- Exported or externally visible functions include `ar9003_hw_set_chain_masks`, `ar9003_hw_init_rate_txpower`, `ar9003_hw_attach_phy_ops`, `ar9003_hw_bb_watchdog_check`, `ar9003_hw_bb_watchdog_dbg_info`, and `ar9003_hw_disable_phy_restart`.
- Important private operation hooks include `rf_set_freq`, `spur_mitigate_freq`, `compute_pll_control`, `set_channel_regs`, `init_bb`, `process_ini`, `set_rfmode`, `mark_phy_inactive`, `set_delta_slope`, `rfbus_req`, `rfbus_done`, `ani_control`, `do_getnf`, `ani_cache_ini_regs`, `set_radar_params`, and `fast_chan_change`.
- Important public operation hooks include antenna-diversity get/set, spectral scan config/trigger/wait, optional BT antenna diversity, and TX99 controls.
- Key data structures include `struct ath_hw`, `struct ath9k_channel`, `struct chan_centers`, `struct ar5416IniArray`, `struct ar5416AniState`, `struct ath9k_ani_default`, `struct ath_hw_radar_conf`, `struct ath_hw_antcomb_conf`, and `struct ath_spec_scan`.
- Static mapping tables convert OFDM/MCS rates into power table indices and define ANI default adjustment tables for first-step and spur-immunity levels.

## Control Flow
- Channel frequency programming starts in `ar9003_hw_set_channel`: it computes synthesizer center frequency, selects 2 GHz or 5 GHz channel selector math with chip/clock-specific fractional modes, programs synthesizer registers, toggles load, and updates `ah->curchan`.
- Spur mitigation uses `ar9003_hw_spur_mitigate`: for most chips it configures MRC CCK mitigation, then clears and configures OFDM spur filters based on EEPROM spur bins, HT20/HT40 primary-channel placement, and special AR9565 dual-mask handling.
- Reset/initialization paths call `ar9003_hw_process_ini`, which selects the mode index, programs split SOC/MAC/BB/radio INI arrays, applies RX/TX gain arrays, handles fast-clock and Japan channel 2484 cases, applies overrides, configures channel registers and chain masks, and reapplies tx power.
- `ar9003_hw_override_ini` applies chip-specific post-INI fixes: RX abort/disable, multicast key search disable, aggregation WEP fixes, calibration capability discovery, and derived sleep-clock values for 25/40 MHz SoC chips.
- Channel register setup uses `ar9003_hw_set_channel_regs` for HT20/HT40 baseband and MAC mode and `ar9003_hw_set_rfmode` for dynamic CCK/OFDM, fast clock, half/quarter rate overlap windows.
- ANI changes flow through `ar9003_hw_ani_control`, which adjusts OFDM weak-signal thresholds, first-step thresholds, spur-immunity thresholds, and MRC CCK enable bits while updating `ah->ani` and debug counters.
- Radar and spectral scan flows program radar thresholds, FFT enable, spectral sample count/period/FFT-period, trigger active scan, and poll completion.
- Fast channel changes use `ar9003_hw_fast_chan_change`, which reloads only post-INI and gain arrays when the modal index changes, then sets RF mode.
- BB watchdog support reads and classifies signatures, applies targeted FIR-power recovery for one DFS signature, decides whether a full reset is required, configures watchdog timing, stores status outside ISR context, and can disable PHY restart for unsupported-rate RX hangs.

## Dependencies
- Includes `hw.h`, `ar9003_phy.h`, and `ar9003_eeprom.h`.
- Uses register and bitfield macros from ath9k (`REG_READ`, `REG_WRITE`, `REG_RMW_FIELD`, `REG_WRITE_ARRAY`, `SM`, `MS`, `DO_DELAY`) and channel predicates (`IS_CHAN_2GHZ`, `IS_CHAN_5GHZ`, `IS_CHAN_HT40`, `IS_CHAN_A_FAST_CLOCK`, half/quarter rate checks).
- Uses EEPROM helpers such as `ar9003_get_spur_chan_ptr` and gain-index helpers such as `ar9003_hw_get_rx_gain_idx`.
- Uses revision predicates for AR9300, AR9330, AR9340, AR9462, AR9485, AR9531, AR9550, AR9561, AR9565, and AR9580.
- Optional BT antenna diversity code is compiled under `CONFIG_ATH9K_BTCOEX_SUPPORT`.

## Integration Points
- `ar9003_hw_attach_phy_ops` binds this file into the generic ath9k hardware abstraction layer; most functions are reached indirectly through operation tables.
- The channel reset path integrates set-channel, PLL, INI programming, channel regs, RF mode, baseband activation, delta slope, spur mitigation, txpower, and calibration state.
- ANI integrates with noise immunity logic and updates `ah->stats` counters used by driver diagnostics.
- Noise-floor reads populate arrays consumed by generic ath9k NF calibration.
- Radar and spectral scan hooks connect PHY register programming to DFS and spectral scan users.
- BT antenna diversity integrates with coexistence support on AR9485/AR9565, EEPROM antenna-diversity controls, and `AR_BTCOEX_WL_LNADIV`.
- TX99 hooks support continuous transmit test mode and direct rate-power programming.

## Risks
- The file is highly chip-revision dependent; a wrong revision predicate or register offset can misprogram RF, gain, spur, or watchdog behavior.
- INI programming order matters because later overrides and channel register writes assume base tables are already loaded.
- Fast channel change reloads a subset of INI arrays; any modal setting outside those arrays may remain stale across bands or widths.
- Spur mitigation uses EEPROM spur bins and several HT40 primary-channel calculations; incorrect offsets can enable filters on the wrong subchannel.
- ANI writes multiple threshold fields relative to cached INI defaults. If `ani_cache_ini_regs` is not called after reset, subsequent ANI adjustments can be based on stale defaults.
- BB watchdog signature handling intentionally avoids full reset for some hangs; misclassification could leave a PHY hang unresolved.

## Test/Build Signals
- Compile coverage should include base builds and `CONFIG_ATH9K_BTCOEX_SUPPORT` builds for the optional antenna-diversity hook.
- Runtime debug signals include `ath_dbg` output for ANI changes, watchdog enable/disable/status, spectral wait failures, and invalid tx-chain masks.
- Functional validation should cover 2 GHz/5 GHz, HT20/HT40, fast-clock 5 GHz, half/quarter rate, channel 2484, each supported SoC revision family, fast channel changes, spur-bin configurations, radar/spectral scan operation, TX99 start/stop, and watchdog signatures.

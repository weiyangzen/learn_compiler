# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_calib.c

## Purpose

`ar9003_calib.c` implements AR9003 calibration support for ath9k. It manages periodic IQ mismatch calibration, initial AGC/offset/filter/peak-detect calibration, transmit IQ calibration, carrier-leak calibration table reuse, RTT-assisted calibration for PCOEM hardware, dynamic OSDAC selection for AR9550, manual peak-detect calibration, and calibration operation attachment. It is the main calibration control file for AR9003-family hardware in this subset.

## Important APIs/Data Structures

- Calibration constants: `MAX_MEASUREMENT`, `MAX_MAG_DELTA`, `MAX_PHS_DELTA`, `MAXIQCAL`, `OFF_UPPER_LT`, `OFF_LOWER_LT`, and `DELPT`.
- `struct coeff`: stores per-chain/per-measurement magnitude and phase coefficients across up to three TX IQ calibration passes, plus current IQ correction coefficients.
- `enum ar9003_cal_types`: currently defines `IQ_MISMATCH_CAL = BIT(0)`.
- `iq_cal_single_sample`: `struct ath9k_percal_data` binding IQ mismatch calibration to collect and post-process callbacks.
- Periodic calibration APIs installed into ops: `ar9003_hw_setup_calibration()` and `ar9003_hw_calibrate()`.
- Initial calibration variants: `ar9003_hw_init_cal_pcoem()` for PCOEM hardware and `ar9003_hw_init_cal_soc()` for other SoC paths.
- Attach entry point: `ar9003_hw_attach_calib_ops(struct ath_hw *ah)`.
- Key helpers include `ar9003_hw_iqcal_collect()`, `ar9003_hw_iqcalibrate()`, `ar9003_hw_tx_iq_cal_run()`, `ar9003_hw_tx_iq_cal_post_proc()`, `ar9003_hw_tx_iq_cal_reload()`, `ar9003_hw_manual_peak_cal()`, `ar9003_hw_cl_cal_post_proc()`, and `do_ar9003_agc_cal()`.

## Control Flow

Periodic calibration flows through the ops hook:

1. `ar9003_hw_calibrate()` receives channel, chainmask, and `longcal`.
2. If a calibration list entry is running or waiting, it calls `ar9003_hw_per_calibration()`.
3. `ar9003_hw_per_calibration()` polls `AR_PHY_TIMING4_DO_CAL`, collects samples via the current calibration callback, and post-processes once enough samples have accumulated.
4. Finished calibration marks `caldata->CalValid` and advances to the next calibration list entry, if any.
5. On long calibrations, noise-floor calibration is handled by `ath9k_hw_getnf()`, `ath9k_hw_loadnf()`, and `ath9k_hw_start_nfcal()`.

Initial calibration splits by hardware type:

- `ar9003_hw_init_cal_pcoem()` uses chip chainmasks, optionally restores or runs RTT calibration, coordinates MCI calibration requests for 2 GHz, enables TX carrier-leak calibration as needed, optionally enables TX IQ-on-AGC calibration, runs AGC calibration, performs manual peak calibration, post-processes/reloads TX IQ and carrier-leak data, handles RTT history, restores runtime chainmasks, and initializes the periodic calibration list.
- `ar9003_hw_init_cal_soc()` uses chip chainmasks, enables carrier-leak calibration when configured, handles separate or AGC-coupled TX IQ calibration, runs dynamic OSDAC selection for AR9550 2 GHz, runs manual peak calibration, performs AGC calibration, does AR9550 median-style repeated TX IQ post-processing when needed, restores chainmasks, and initializes periodic calibration.

TX IQ post-processing reads channel-info memory, computes correction coefficients with `ar9003_hw_calc_iq_corr()`, applies outlier detection or AR9550 median selection, writes coefficient tables, and optionally stores reusable coefficients in `ah->caldata`.

## Dependencies

- Includes `hw.h`, `hw-ops.h`, `ar9003_phy.h`, `ar9003_rtt.h`, and `ar9003_mci.h`.
- Uses register helpers: `REG_READ`, `REG_WRITE`, `REG_SET_BIT`, `REG_CLR_BIT`, `REG_RMW_FIELD`, and `REG_READ_FIELD`.
- Uses calibration list/data helpers and macros such as `INIT_CAL`, `INSERT_CAL`, `ath9k_hw_reset_calibration`, `struct ath9k_cal_list`, and `struct ath9k_percal_data`.
- Uses hardware revision/channel predicates including `AR_SREV_9300_20_OR_LATER`, `AR_SREV_9485_OR_LATER`, `AR_SREV_9340`, `AR_SREV_9550`, `AR_SREV_9561`, `AR_SREV_9531`, `AR_SREV_9003_PCOEM`, `AR_SREV_9330_11`, `IS_CHAN_2GHZ`, `IS_CHAN_HALF_RATE`, and `IS_CHAN_QUARTER_RATE`.
- Integrates with MCI helpers (`ath9k_hw_mci_is_enabled`, `ar9003_mci_init_cal_req`, `ar9003_mci_init_cal_done`) and RTT helpers (`ar9003_hw_rtt_*`).
- Uses kernel helpers such as `abs`, `swap`, `set_bit`, `clear_bit`, `test_bit`, `memset`, and `udelay`.

## Integration Points

- `ar9003_hw_attach_calib_ops()` installs `priv_ops->init_cal`, `priv_ops->init_cal_settings`, `priv_ops->setup_calibration`, and `ops->calibrate`.
- `ah->enabled_cals`, `ah->supp_cals`, `ah->caldata`, `ah->cal_list_*`, `ah->rxchainmask`, `ah->txchainmask`, and capability chainmasks are central integration state.
- Calibration results are persisted in `ath9k_hw_cal_data`, including `CalValid`, `tx_corr_coeff`, `num_measures`, `cal_flags`, `tx_clcal`, and `caldac`.
- Initial calibration coordinates with Bluetooth coexistence/MCI on 2 GHz when AGC calibration runs.
- RTT integration can restore previous RTT data, run new RTT calibration, fill/load RTT history, and disable RTT afterward.
- Register programming touches AGC control, IQ calibration status/control, channel-info memory, RX IQ correction, TX correction coefficient tables, carrier-leak tables, and 65 nm RF/BB per-chain registers.

## Risks

- Calibration code is highly hardware-specific and timing-sensitive; failed waits return false and can leave calibration disabled or incomplete.
- Many paths depend on chip revision predicates; incorrect revision matching can run the wrong calibration sequence.
- `ar9003_hw_dynamic_osdac_selection()` loops until all three chains settle, but it reads and adjusts all three chain registers regardless of runtime chainmask, relying on hardware assumptions.
- TX IQ calculation has multiple divide-by-zero and sanity checks; invalid channel-info samples skip coefficient programming.
- `ar9003_hw_tx_iq_cal_post_proc()` uses a static `struct coeff`, so stale coefficient data across calls is a risk if not overwritten for every active measurement/pass combination.
- PCOEM/RTT paths temporarily change chainmasks and AGC control bits; failure paths must preserve enough state for subsequent reset or calibration attempts.
- Manual peak calibration directly overrides RF gain and RXON fields; incorrect cleanup would affect receive behavior.
- Reusable calibration flags can skip expensive calibration and reload stored tables, so stale or cross-channel data would degrade RF behavior.

## Test/Build Signals

- Build signal: all register macros, hardware predicate macros, calibration structs, and private/public ops fields must be defined consistently by included headers.
- Runtime success signals include successful `ath9k_hw_wait()` polling, valid `CalValid` bits, set `TXIQCAL_DONE`/`TXCLCAL_DONE`/`SW_PKDET_DONE` flags when appropriate, and successful return from initial calibration functions.
- Runtime failure signals include debug logs for IQ calibration failure, AGC timeout, divide-by-zero guards, invalid TX IQ result checks, and false returns from initial calibration paths.
- Hardware test coverage should span PCOEM and SoC paths, AR9550 median calibration, AR9485-or-later TX IQ-on-AGC, half/quarter-rate channel skip behavior, 2 GHz MCI coordination, RTT-capable devices, TX carrier-leak reuse, and periodic long noise-floor calibration.

# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_paprd.c

## Purpose
`ar9003_paprd.c` implements PAPRD (Peak-to-Average Power Ratio Reduction) setup and training for AR9003 hardware. It computes training power, configures PAPRD trainer registers, reads channel-info training samples, builds PA correction curves, writes per-chain PA memory tables, and exposes helpers for enabling PAPRD and checking training completion.

## Important APIs/Data Structures
- Public/exported functions are `ar9003_paprd_enable`, `ar9003_paprd_populate_single_table`, `ar9003_paprd_setup_gain_table`, `ar9003_paprd_create_curve`, `ar9003_paprd_init_table`, `ar9003_paprd_is_done`, and `ar9003_is_paprd_enabled`.
- `struct ath_hw` stores PAPRD runtime fields including `paprd_ratemask`, `paprd_ratemask_ht40`, `paprd_target_power`, `paprd_training_power`, `paprd_gain_table_entries`, `paprd_gain_table_index`, `paprd_table_write_done`, chain masks, current channel, and hardware caps/config.
- `struct ath9k_hw_cal_data` stores generated `pa_table[chain]` values and `small_signal_gain[chain]`.
- `create_pa_curve` is the core fixed-point curve fitting routine. It consumes lower/upper channel-info sample arrays, produces a `PAPRD_TABLE_SZ` PA table, and returns a small-signal gain value.
- Important register groups come from `ar9003_phy.h`: PAPRD control/trainer/status registers, PAPRD memory tables, PA gain registers, power-rate registers, TPC/thermal/voltage registers, TX gain table, and channel-info memory registers.

## Control Flow
- `ar9003_paprd_enable` optionally disables PAPRD in configured 5 GHz sub-bands, marks the PA table as written, reapplies tx power when enabling, and toggles PAPRD enable bits for active TX chains.
- `ar9003_paprd_init_table` calls `ar9003_paprd_setup_single_table` to configure trainer and PAPRD control registers, then snapshots the hardware TX gain table via `ar9003_paprd_get_gain_table`.
- Training power is selected by `ar9003_get_training_power_2g` or `ar9003_get_training_power_5g`, with chip-specific rules and delta checks against `paprd_target_power`.
- `ar9003_paprd_setup_single_table` programs AM2AM/AM2PM/HT40 masks, per-chain single-table mode, adaptive correction controls, trainer loopback/gain/correlation settings, quick-drop values, ADC desired size, sample count, and pre/post scaling constants.
- Before a training packet, `ar9003_paprd_setup_gain_table` computes desired gain with thermal/voltage/OLPC/closed-loop corrections, selects the first gain-table index meeting that target, forces the decomposed TX gain fields, and clears the train-done bit.
- After training, `ar9003_paprd_create_curve` reads 48 lower and 48 upper channel-info words, invokes `create_pa_curve`, optionally requests retraining through `ar9003_paprd_retrain_pa_in`, clears train-done, and returns success, `-ENOMEM`, `-2`, or `-EINPROGRESS`.
- `ar9003_paprd_populate_single_table` writes the computed PA table into the selected chain's PAPRD memory, writes the small-signal gain into the chain PA gain register, and stores training power in PAPRD control registers for enabled chains.
- `ar9003_paprd_is_done` reads the trainer done bit and, except on AR9485, rejects done status when AGC2 power is below the ideal range.

## Dependencies
- Includes `hw.h` and `ar9003_phy.h`, with exported symbols via `<linux/export.h>`.
- Uses EEPROM/config helpers such as `ar9003_get_paprd_rate_mask_ht20` and `ar9003_get_paprd_scale_factor`.
- Uses chip revision predicates including `AR_SREV_9330`, `AR_SREV_9340`, `AR_SREV_9462`, `AR_SREV_9485`, `AR_SREV_9550`, and `AR_SREV_9565`.
- Uses kernel helpers `kmalloc_array`, `kfree`, `memset`, `abs`, `min_t`, `fls`, and `GFP_KERNEL`.
- Depends on rate/power constants, chain masks, and calibration data structures from ath9k core headers.

## Integration Points
- PAPRD setup is part of transmit-power calibration and can trigger `ath9k_hw_apply_txpower` when enabling correction.
- It depends on prior channel selection and txpower programming because training-power and gain calculations read rate power and TPC registers.
- PAPRD table creation integrates with the channel-info capture memory path and stores results in per-channel calibration data for later population.
- Chain selection follows `ah->caps.tx_chainmask`, `ah->caps.max_txchains`, and `ah->txchainmask`.
- `ar9003_is_paprd_enabled` is the policy check combining hardware capability `ATH9K_HW_CAP_PAPRD` and runtime `enable_paprd`.

## Risks
- `create_pa_curve` performs complex fixed-point math with many division and scale steps; it guards several zero cases but remains sensitive to malformed or sparse training samples.
- Training-power selection returns `-ERANGE` when target deltas exceed the scale factor, which can disable PAPRD table initialization for a channel.
- Chip-specific constants and retraining rules are embedded directly; incorrect revision matching can produce bad PA curves or endless retraining.
- `ar9003_paprd_setup_gain_table` increments `gain_index` until a table index meets desired gain; if desired gain exceeds all entries, the selected index can reach the table size and relies on caller/hardware data being sane.
- The 5 GHz PAPRD disable bits are encoded in high bits of the HT20 rate mask, so policy and rate mask share one field.
- Register programming applies some values to all enabled chains even when table population is per-chain; chainmask mismatches can leave stale correction state.

## Test/Build Signals
- Build requires PAPRD register definitions from `ar9003_phy.h` and ath9k calibration structures.
- Runtime debug uses `ath_dbg(..., CALIBRATE, ...)` for training power, target power, masks, AGC2 power, and invalid chain masks.
- Useful validation includes 2 GHz and 5 GHz HT20/HT40 training, each supported chip revision path, single/dual/triple TX chain masks, 5 GHz sub-band disable policy, retraining on AR9485/AR9330, and failure cases for sparse channel-info samples.

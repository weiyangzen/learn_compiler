# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_aic.c

## Purpose

`ar9003_aic.c` implements AR9003 AIC calibration and runtime setup for Bluetooth/WLAN coexistence interference cancellation. It programs AIC gain SRAM, starts calibration, collects per-Bluetooth-channel calibration SRAM, post-processes missing channels by interpolation or extrapolation, loads normal operating SRAM, and attaches the AIC enable hook into ath9k private hardware operations. In the current file, `ar9003_hw_is_aic_enabled()` returns `false` unconditionally, so the machinery is present but deliberately disabled pending complete hardware and driver-layer support.

## Important APIs/Data Structures

- `com_att_db_table[ATH_AIC_MAX_COM_ATT_DB_TABLE]`: common attenuation lookup values `{0, 3, 9, 15, 21, 27}`.
- `aic_lin_table[ATH_AIC_MAX_AIC_LIN_TABLE]`: linearized path-gain lookup table used to translate attenuation indices into signed linear gains.
- `ar9003_hw_is_aic_enabled(struct ath_hw *ah)`: private-op predicate for AIC availability; currently always disables AIC.
- `ar9003_aic_gain_table(struct ath_hw *ah)`: programs LNA gain differences and the AIC attenuation gain table into AIC SRAM.
- `ar9003_aic_cal_start(struct ath_hw *ah, u8 min_valid_count)`: clears calibration SRAM, writes AIC control registers, enables BT reference signaling, and starts calibration.
- `ar9003_aic_cal_post_process(struct ath_hw *ah)`: decodes raw SRAM fields, fills invalid BT channels, and re-encodes normalized SRAM values.
- Public helpers declared in `ar9003_aic.h`: `ar9003_aic_calibration()`, `ar9003_aic_start_normal()`, `ar9003_aic_cal_reset()`, and `ar9003_aic_calibration_single()`.
- `ar9003_hw_attach_aic_ops(struct ath_hw *ah)`: installs `priv_ops->is_aic_enabled`.
- State is stored through `ah->btcoex_hw.aic` fields such as `aic_sram`, `aic_cal_start_time`, `aic_caled_chan`, `aic_cal_state`, and `aic_enabled`.

## Control Flow

The normal staged calibration path is a state machine:

1. `ar9003_aic_calibration()` sees `AIC_CAL_STATE_IDLE` and calls `ar9003_aic_cal_start(ah, 1)`.
2. `ar9003_aic_cal_start()` clears AIC calibration SRAM, programs AIC control registers, writes the gain table, enables the Bluetooth AIC reference bit, records TSF time, starts calibration by toggling B1 control bits, and moves to `AIC_CAL_STATE_STARTED`.
3. Later calls enter `ar9003_aic_cal_continue(ah, false)`, which checks the configured channel count, tests `AR_PHY_AIC_CAL_ENABLE` for completion, reads valid SRAM entries from B1 SRAM data, counts newly calibrated channels, and either restarts calibration or calls `ar9003_aic_cal_done()`.
4. `ar9003_aic_cal_done()` disables the BT reference signal and calls post-processing; success becomes `AIC_CAL_STATE_DONE`, failure becomes `AIC_CAL_STATE_ERROR`.
5. `ar9003_aic_start_normal()` requires the done state, rewrites the gain table, writes processed SRAM values back to B1 SRAM, programs several normal-mode registers, and marks AIC enabled.

`ar9003_aic_calibration_single()` compresses this into one blocking-style sequence by starting calibration with the configured channel count and calling `ar9003_aic_cal_continue(ah, true)`, which waits up to 10000 loops of `udelay(100)` for completion.

## Dependencies

- Includes `hw.h`, `hw-ops.h`, `ar9003_mci.h`, `ar9003_aic.h`, `ar9003_phy.h`, and `reg_aic.h`.
- Uses register helpers and field macros: `REG_WRITE`, `REG_READ`, `REG_SET_BIT`, `REG_CLR_BIT`, `SM`, and `MS`.
- Uses AIC register and field names from `reg_aic.h` and AR9003 PHY register names from `ar9003_phy.h`.
- Uses MCI configuration bits including `ATH_MCI_CONFIG_DISABLE_AIC` and `ATH_MCI_CONFIG_AIC_CAL_NUM_CHAN`.
- Uses common kernel helpers/types such as `memset`, `abs`, `clamp`, `udelay`, `bool`, `u8`, `u16`, `u32`, `int16_t`, and `int8_t`.

## Integration Points

- Hooks into ath9k through `ar9003_hw_attach_aic_ops()` by assigning `ath_hw_private_ops::is_aic_enabled`.
- Shares state with Bluetooth coexistence/MCI through `ah->btcoex_hw.mci` and `ah->btcoex_hw.aic`.
- Uses `ATH_AIC_BT_JUPITER_CTRL` to enable and disable the Bluetooth-side AIC reference signal.
- Calibration data produced here is consumed by `ar9003_aic_start_normal()` to load AIC SRAM for runtime interference cancellation.
- Debug logging uses `ath_dbg(common, MCI, ...)` in the calibration continuation path.

## Risks

- AIC is intentionally disabled by an unconditional `return false`; enabling it requires revisiting driver-layer readiness, not just removing that line.
- `ar9003_aic_find_index(0, value)` can return `-1`; post-processing subtracts `fixed_com_att_db` and clamps later, so invalid lookup results collapse to boundary values rather than a hard failure.
- Blocking single calibration can wait roughly one second in 100 microsecond increments.
- Post-processing depends on at least enough valid SRAM channels for interpolation/extrapolation; too few valid channels produce `AIC_CAL_STATE_ERROR`.
- Several normal-mode writes use raw addresses with a FIXME, increasing maintainability and porting risk.
- The completion check intentionally uses `AR_PHY_AIC_CAL_ENABLE` instead of a done bit because the done bit may not assert, so timing-sensitive hardware behavior is embedded in the logic.

## Test/Build Signals

- Build signal: this file requires all AIC register field macros and `struct ath9k_hw_aic` members to match the accessed names.
- Runtime success signals are `AIC_CAL_STATE_DONE` and a zero return from `ar9003_aic_start_normal()`.
- Error signals include `AIC_CAL_STATE_ERROR`, `ar9003_aic_start_normal()` returning `1` when calibration is not done, and debug output that calibration did not finish after the expected interval.
- Hardware validation should verify staged and single calibration, valid SRAM interpolation across all `ATH_AIC_MAX_BT_CHANNEL` entries, Bluetooth reference toggling, and normal-mode cancellation behavior.

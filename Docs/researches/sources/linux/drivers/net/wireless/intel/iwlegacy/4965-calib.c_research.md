# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/4965-calib.c

## Purpose

`4965-calib.c` implements runtime calibration algorithms for 4965-family iwlegacy devices. It initializes and updates receiver sensitivity thresholds, adjusts OFDM/CCK auto-correlation and energy thresholds from firmware statistics, detects disconnected antenna chains, computes differential RX gain corrections, sends calibration commands to firmware, and resets runtime calibration state after association/startup.

## Important APIs and data structures

- `struct stats_general_data` is a local normalized view of beacon silence RSSI and beacon energy values for chains A/B/C.
- `struct il_sensitivity_data` in `struct il_priv` stores sensitivity thresholds, false-alarm history, CCK energy histories, previous state, and last firmware counters.
- `struct il_sensitivity_ranges` from `il->hw_params.sens` supplies min/max bounds and defaults for OFDM/CCK auto-correlation, energy, Barker correlation, and CCA thresholds.
- `struct il_chain_noise_data` in `struct il_priv` stores chain-noise accumulation, signal/noise sums, disconnected-chain flags, delta-gain codes, active chain mask, calibration state, and one-shot radio-write flag.
- Firmware command structures used here include `struct il_sensitivity_cmd` for `C_SENSITIVITY` and `struct il_calib_diff_gain_cmd` for `C_PHY_CALIBRATION`.
- Firmware statistics are read from `struct il_notif_stats`, `struct stats_rx_non_phy`, and `struct stats_rx_phy`.

## Control flow

Sensitivity initialization starts in `il4965_init_sensitivity()`. If sensitivity calibration is enabled and ranges are available, it clears `il->sensitivity_data`, initializes CCK state/history and OFDM/CCK thresholds from hardware ranges, zeros last false-alarm and bad-PLCP counters, and writes the initial sensitivity table through `il4965_sensitivity_write()`.

Periodic sensitivity calibration is driven by `il4965_sensitivity_calibration(il, resp)`, typically from firmware statistics notifications. It returns early when disabled, not associated, interference data is unavailable, or RX enable time is zero. Under `il->lock`, it extracts channel load, false alarms, PLCP errors, beacon silence RSSI, and beacon energy from the stats response, then releases the lock. The code converts monotonically increasing firmware counters into deltas, sums false alarms and bad PLCP into normalized FA values, runs `il4965_sens_auto_corr_ofdm()` for OFDM and `il4965_sens_energy_cck()` for CCK, then writes changed thresholds to firmware.

`il4965_sens_auto_corr_ofdm()` compares normalized false alarms against min/max targets scaled by actual RX enable time. Too many false alarms increase auto-correlation thresholds to reduce sensitivity; too few decrease them to increase sensitivity, always clamped to `il_sensitivity_ranges`.

`il4965_sens_energy_cck()` performs a richer CCK algorithm. It tracks maximum silence RSSI over a 20-beacon history, maximum/minimum beacon energy over a 10-beacon history, counts consecutive too-few false-alarm beacons, adjusts CCK energy threshold and auto-correlation values based on too many/too few/good false-alarm states, and enforces a threshold floor so desired beacon energy remains receivable.

`il4965_sensitivity_write()` prepares the legacy sensitivity table with `il4965_prepare_legacy_sensitivity_tbl()`, compares it with `il->sensitivity_tbl`, and sends an asynchronous `C_SENSITIVITY` command only when values changed.

Chain-noise calibration runs in `il4965_chain_noise_calibration()`. While `data->state == IL_CHAIN_NOISE_ACCUMULATE`, it accepts only statistics for the current associated channel/band with interference data available, accumulates beacon silence noise and beacon signal for A/B/C chains, and waits for `il->cfg->chain_noise_num_beacons`. When enough beacons are collected, `il4965_find_disconn_antenna()` averages signal, marks chains with excessive path loss as disconnected while masking invalid hardware chains, ensures at least one valid TX chain remains connected, and stores `active_chains`. Then `il4965_gain_computation()` finds the lowest-noise connected chain, computes delta gain codes for other connected chains, sends a one-time `C_PHY_CALIBRATION` differential gain command, marks calibration complete, optionally updates RXON chain flags through `il->ops->update_chain_flags`, and refreshes power mode.

`il4965_reset_run_time_calib()` clears sensitivity and chain-noise state, initializes all delta gain codes to `CHAIN_NOISE_DELTA_GAIN_INIT_VAL`, and asks firmware for asynchronous statistics.

## Dependencies

The file includes `common.h` and `4965.h`, and depends on mac80211 association state through `il_is_any_associated()`. It uses firmware command helpers `il_send_cmd()` and `il_send_cmd_pdu()`, statistics request helper `il_send_stats_request()`, power helper `il_power_update_mode()`, driver spinlock `il->lock`, hardware parameters (`valid_rx_ant`, `valid_tx_ant`, `tx_chains_num`, sensitivity ranges), and config fields (`valid_rx_ant`, `valid_tx_ant`, `chain_noise_num_beacons`). Constants for calibration thresholds, table indexes, antenna masks, and state values are supplied by local headers.

## Integration points

- Statistics handlers in the 4965 driver path feed `struct il_notif_stats` responses into sensitivity and chain-noise calibration.
- Firmware receives threshold updates through `C_SENSITIVITY` and differential gain updates through `C_PHY_CALIBRATION`.
- RXON/scan/TX behavior can consume `il->chain_noise_data.active_chains`; after chain-noise completion, `il->ops->update_chain_flags` lets hardware-specific code update chain flags.
- Runtime reset is used around association/startup so the next sequence of statistics can reinitialize sensitivity and chain-noise baselines.
- Calibration can be disabled independently through `il->disable_sens_cal` and `il->disable_chain_noise_cal`.

## Risks

- Firmware counters are monotonic but may wrap or reset; the delta logic handles decreases by resetting baselines, but incorrect assumptions can distort sensitivity decisions.
- Normalized false-alarm math multiplies by `200 * 1024`; callers must ensure input ranges stay within `u32` expectations.
- Chain-noise calibration is stateful and one-shot. If statistics for the wrong channel are accepted or state is reset at the wrong time, active-chain decisions can be wrong until the next reset.
- The disconnected-antenna algorithm compensates for all-zero reports by masking hardware-valid chains, but bad `valid_rx_ant` or `valid_tx_ant` configuration can still produce unsafe chain masks.
- `il4965_sensitivity_write()` suppresses unchanged commands by comparing cached tables; any external firmware-side reset requires the cache to be reset too or values may not be resent.
- Spinlock coverage intentionally protects statistics extraction, not the later algorithm updates. Future concurrency changes need to preserve consistent ownership of `sensitivity_data` and `chain_noise_data`.

## Test/build signals

- Build coverage requires the 4965 iwlegacy path and should include calibration constants/table indexes from `4965.h`.
- On association, runtime calibration reset should issue an asynchronous stats request and set delta-gain codes to the init value.
- With valid statistics, sensitivity calibration should send an initial `C_SENSITIVITY`, then only send changed tables on later updates.
- Chain-noise calibration should accumulate exactly the configured number of beacons for the associated channel, compute active chains within the valid RX mask, send at most one differential-gain calibration command, transition to `IL_CHAIN_NOISE_DONE`, and call power update.
- Disabled calibration flags should make the public calibration entry points return without firmware commands.

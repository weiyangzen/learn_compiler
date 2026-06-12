# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/calib.c

## Purpose

`calib.c` implements DVM calibration support for Intel AGN devices. It has two main jobs:

- Cache and replay initialization calibration results from firmware.
- Run runtime calibration algorithms for receiver sensitivity and chain-noise/gain balancing after association.

The runtime calibration code consumes firmware statistics, adjusts driver-side calibration state in `struct iwl_priv`, and sends firmware commands such as `SENSITIVITY_CMD` and `REPLY_PHY_CALIBRATION_CMD` through the DVM command interface.

## Important APIs/Data Structures

- `struct iwl_calib_result` stores one cached init calibration command in `priv->calib_results`. It contains a list node, command length, and flexible `struct iwl_calib_cmd`.
- `struct statistics_general_data` is a local normalized subset of RX non-PHY statistics used by sensitivity calibration: silence RSSI and beacon energy for chains A/B/C.
- Public APIs:
  - `iwl_send_calib_results()` replays each cached calibration command to firmware.
  - `iwl_calib_set()` inserts or replaces one cached calibration result by calibration opcode.
  - `iwl_calib_free_results()` frees all cached calibration results.
  - `iwl_init_sensitivity()` initializes sensitivity state and sends the first sensitivity table.
  - `iwl_sensitivity_calibration()` updates sensitivity from current statistics.
  - `iwl_chain_noise_calibration()` accumulates beacon signal/noise data and computes active chains plus gain deltas.
  - `iwl_reset_run_time_calib()` clears runtime calibration state and requests fresh statistics.
- Important private helpers:
  - `iwl_sens_energy_cck()` adjusts CCK energy and autocorrelation thresholds.
  - `iwl_sens_auto_corr_ofdm()` adjusts OFDM autocorrelation thresholds.
  - `iwl_prepare_legacy_sensitivity_tbl()` writes `struct iwl_sensitivity_data` into firmware table indexes.
  - `iwl_sensitivity_write()` and `iwl_enhance_sensitivity_write()` send legacy or enhanced `SENSITIVITY_CMD` payloads.
  - `iwl_find_disconn_antenna()` marks disconnected antenna chains based on average beacon signal strength.
  - `iwlagn_gain_computation()` computes differential gain codes and sends a chain-noise gain calibration command.

## Control Flow

Initialization calibration flow:

1. Firmware calibration results are stored by `iwl_calib_set()`.
2. The function allocates enough memory for the flexible command data, copies the command, and replaces any existing result with the same `hdr.op_code`.
3. `iwl_send_calib_results()` later iterates `priv->calib_results` and sends each result as `REPLY_PHY_CALIBRATION_CMD`.
4. `iwl_calib_free_results()` deletes and frees all cached entries during cleanup.

Sensitivity flow:

1. `iwl_init_sensitivity()` exits if sensitivity calibration is disabled or no sensitivity range table exists.
2. It resets `priv->sensitivity_data`, seeds thresholds from `priv->hw_params.sens`, and writes either the enhanced or legacy sensitivity command depending on `priv->fw->enhance_sensitivity_table`.
3. `iwl_sensitivity_calibration()` requires association and `INTERFERENCE_DATA_AVAILABLE`.
4. It reads RX statistics under `priv->statistics.lock`, computes deltas from monotonic false-alarm and bad-PLCP counters, and combines them into normalized false-alarm values.
5. OFDM and CCK algorithms adjust thresholds within hardware range limits.
6. If the generated table differs from the previous table, the updated sensitivity command is sent asynchronously.

Chain-noise flow:

1. `iwl_reset_run_time_calib()` clears sensitivity and chain-noise state, initializes delta gain codes, and requests statistics.
2. `iwl_chain_noise_calibration()` runs only when chain-noise calibration is enabled and state is `IWL_CHAIN_NOISE_ACCUMULATE`.
3. It verifies interference data and ensures the statistics match the associated BSS RXON channel and band.
4. It accumulates beacon signal and silence-noise values for `IWL_CAL_NUM_BEACONS`.
5. After enough beacons, it determines active chains. Advanced Bluetooth coexistence bypasses disconnected-antenna detection and trusts valid NVM antennas.
6. It computes average noise, sends gain deltas through `iwlagn_gain_computation()`, updates chain flags, marks calibration done, and refreshes power mode.

## Dependencies

This file includes Linux allocation and mac80211 headers plus DVM/iwlwifi headers: `iwl-trans.h`, `dev.h`, `calib.h`, and `agn.h`.

Key dependencies include:

- `struct iwl_priv` fields: `calib_results`, `sensitivity_data`, `sensitivity_tbl`, `enhance_sensitivity_tbl`, `chain_noise_data`, `statistics`, `contexts`, `nvm_data`, `hw_params`, `lib`, `fw`, `calib_disabled`, and `phy_calib_chain_noise_gain_cmd`.
- Firmware command structures and constants from `commands.h`: `REPLY_PHY_CALIBRATION_CMD`, `SENSITIVITY_CMD`, `struct iwl_sensitivity_cmd`, `struct iwl_enhance_sensitivity_cmd`, `struct iwl_calib_cmd`, `struct iwl_calib_chain_noise_gain_cmd`, HD table indexes, calibration opcodes, and RXON/statistics flags.
- Runtime helpers declared through `agn.h` and related DVM headers: `iwl_dvm_send_cmd()`, `iwl_dvm_send_cmd_pdu()`, `iwl_is_any_associated()`, `iwl_update_chain_flags()`, `iwl_power_update_mode()`, and `iwl_send_statistics_request()`.
- Kernel helpers such as linked lists, `kmalloc_flex()`, `struct_size()`, endian conversion, spin locks, and overflow checking.

## Integration Points

- Firmware command integration: sends calibration and sensitivity commands to uCode and stores results from firmware init calibration.
- Statistics integration: consumes `priv->statistics.rx_non_phy`, `rx_ofdm`, and `rx_cck` generated by firmware statistics notifications.
- RXON integration: verifies chain-noise statistics against the active BSS RXON context and updates chain flags after calibration.
- Power integration: calls `iwl_power_update_mode()` after chain-noise calibration because chain/power settings may change.
- Debugfs integration: `debugfs.c` exposes `priv->sensitivity_data`, `priv->chain_noise_data`, and `priv->calib_disabled`, making this file's runtime state inspectable and partially controllable.
- Bluetooth coexistence integration: advanced BT coexistence disables disconnected antenna detection and assumes valid antennas are connected.

## Risks

- Calibration algorithms rely on firmware statistics being current, monotonic, and channel-matched. Stale or scan-channel statistics are explicitly filtered for chain noise but still require careful lock-protected access.
- The CCK sensitivity logic uses threshold arithmetic where lower energy values can mean stronger signal; incorrect min/max changes can invert behavior.
- `iwl_calib_set()` uses flexible allocation and length adjustment; mistakes in length calculation could corrupt calibration command replay.
- Runtime sensitivity writes compare against cached tables to avoid redundant commands. If cached tables are not reset when firmware state is reset, the driver may skip a command firmware still needs.
- Chain-noise active chain detection can disable antennas based on path loss. The code has a workaround to keep at least one valid TX chain connected, but unusual NVM antenna masks can still affect RX/TX behavior.
- `iwlagn_gain_computation()` only sends the gain command once per calibration pass due to `radio_write`; state-reset ordering matters.

## Test/Build Signals

- Build signals include successful compilation of flexible allocation, packed command structures, endian conversions, and all referenced DVM helpers.
- Runtime sensitivity signals include `SENSITIVITY_CMD` writes after association, no writes when tables are unchanged, and debugfs `sensitivity` output reflecting changing thresholds.
- Runtime chain-noise signals include accumulation over `IWL_CAL_NUM_BEACONS`, final `IWL_CHAIN_NOISE_DONE` state, `chain_noise` debugfs output showing active chains and gain codes, and successful asynchronous `REPLY_PHY_CALIBRATION_CMD` gain submission.
- Negative-path signals include clean early returns when calibration disable bits are set, when not associated, when RX enable time is zero, or when interference data is unavailable.
- Firmware recovery paths should verify that `iwl_reset_run_time_calib()` triggers a fresh statistics request and resets cached runtime state.

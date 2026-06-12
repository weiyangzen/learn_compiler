# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/devices.c

## Purpose
`devices.c` provides DVM device-family configuration for older Intel Wi-Fi generations. It defines per-family thermal thresholds, NIC register setup, sensitivity ranges, BT coexistence defaults, and channel-switch command builders. The exported `iwl_dvm_*_cfg` objects are selected during DVM op-mode startup based on `trans->mac_cfg->device_family`.

## Important APIs/Data Structures
The file's main outputs are `const struct iwl_dvm_cfg` objects for 1000, 2000, 105, 2030, 5000, 5150, 6000, 6005, 6050, and 6030 families. Each config may provide `set_hw_params`, `set_channel_switch`, `nic_config`, `temperature`, BT parameters, and feature flags such as `adv_thermal_throttle`, `support_ct_kill_exit`, `hd_v2`, `no_idle_support`, `need_temp_offset_calib`, `no_xtal_calib`, `temp_offset_v2`, and `adv_pm`.

Sensitivity tables are expressed as `struct iwl_sensitivity_ranges` instances per family. BT coexistence defaults use `struct iwl_dvm_bt_params` for 2030 and 6030-style devices. Channel-switch paths build either `struct iwl5000_channel_switch_cmd` or dynamically allocated `struct iwl6000_channel_switch_cmd`.

Helper functions include CT threshold setters, NIC config callbacks, temperature conversion for 5150, beacon-time conversion helpers, and family-specific hardware parameter callbacks.

## Control Flow
Startup selects one `iwl_dvm_cfg` in `main.c`; then `iwl_set_hw_params()` calls the selected `set_hw_params()` to install thermal and sensitivity defaults. Later `iwl_nic_config()` may call the selected `nic_config()` to write family-specific CSR/PRPH bits. Statistics handling calls the selected `temperature()` callback.

Channel switching is routed from mac80211 through `priv->lib->set_channel_switch`. The 5000 and 6000 implementations compute a firmware switch time from mac80211's channel-switch count, TSF timestamp, current ucode beacon time, and beacon interval, then send `REPLY_CHANNEL_SWITCH`.

## Dependencies
The file depends on `iwl-io.h`, `iwl-prph.h`, `iwl-nvm-utils.h`, `agn.h`, `dev.h`, and `commands.h`. It also uses Linux unit conversion helpers through `linux/units.h`. Hardware register access goes through transport helpers such as `iwl_set_bit()`, `iwl_write32()`, and `iwl_set_bits_mask_prph()`.

## Integration Points
`main.c` uses these configs to fill `priv->lib`. `power.c` checks `priv->lib->adv_pm`, `no_idle_support`, and BT flags. `main.c` uses `support_ct_kill_exit` for CT-kill command formatting and calls `temperature()` during thermal processing. `mac80211.c` calls the channel-switch hook through `priv->lib`. `lib.c` consumes BT coexistence parameters and sensitivity/chain information indirectly through `priv`.

## Risks
The per-family constants are hardware contract values; incorrect thresholds, sensitivity values, chain-noise scales, or flags can cause poor RF behavior, thermal mismanagement, or firmware assertions. Channel-switch time math is sensitive to beacon interval units, TSF truncation, and ucode beacon-time format. The 6000 channel-switch path allocates a command and must free it after sending. NIC config paths write hardware registers and depend on correct `device_family` matching.

5150 temperature conversion relies on calibration values from `priv->nvm_data`; invalid or missing NVM calibration would distort CT thresholds and runtime temperature reporting.

## Test/Build Signals
Build coverage should include all family config symbols referenced by `main.c`. Runtime signals include successful probe for each supported family, expected "Radio type" and NIC config logs, no firmware assert after CT-kill config or BT config, successful CSA/channel-switch notifications, sane reported temperature on 5150, and stable sensitivity/chain-noise calibration after firmware alive.

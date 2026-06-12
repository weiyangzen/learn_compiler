# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.c

## Purpose
This file implements shared RTL8192D PHY and RF helper logic: serial RF register access, RF register-definition setup, TX power index/channel mapping, RF environment save/restore, IQK/calibration support helpers, scan-time DM pause/resume IO commands, MAC/PHY mode configuration, channel grouping, and RF page coexistence setup.

## Important APIs/Data Structures
Exports include `rtl92d_phy_query_rf_reg`, `rtl92d_phy_set_rf_reg`, `rtl92d_phy_init_bb_rf_register_definition`, `rtl92d_store_pwrindex_diffrate_offset`, `rtl92d_phy_get_hw_reg_originalvalue`, `rtl92d_phy_set_txpower_level`, `rtl92d_phy_enable_rf_env`, `rtl92d_phy_restore_rf_env`, `rtl92d_get_rightchnlplace_for_iqk`, `rtl92d_phy_save_adda_registers`, `rtl92d_phy_save_mac_registers`, `rtl92d_phy_path_adda_on`, `rtl92d_phy_mac_setting_calibration`, `rtl92d_phy_calc_curvindex`, `rtl92d_phy_reset_iqk_result`, `rtl92d_phy_set_io_cmd`, `rtl92d_phy_config_macphymode`, `rtl92d_phy_config_macphymode_info`, `rtl92d_get_chnlgroup_fromarray`, and `rtl92d_phy_config_maccoexist_rfpage`. The `channel_all` table maps 2.4/5 GHz channels to internal positions.

## Control Flow
RF register read/write uses 3-wire serial access through BB register definitions and protects PCI access with `rtl92d_pci_lock`. Initialization fills `rtlphy->phyreg_def` with per-path BB register addresses. TX power flow maps the requested channel to an internal index, reads EFUSE-derived CCK/OFDM power levels, updates current TX power state, and delegates actual RF6052 register writes. IO command flow validates pause/resume requests, backs up or restores DIG initial gain, writes DIG, and reapplies TX power after scan. MAC/PHY mode flow writes MAC PHY control bits and configures RF type/bandset/current band by single/dual MAC mode.

## Dependencies
The file depends on rtlwifi core, RTL8192D `def.h`, `reg.h`, `dm_common.h`, `phy_common.h`, and `rf_common.h`. It uses RF6052 setters from `rf_common.c`, DIG writer from `dm_common.c`, global channel arrays from shared definitions, and many BB/RF register constants.

## Integration Points
Hardware initialization in `rtl8192de/hw.c` calls register-definition setup, MAC/PHY configuration, RF config, IQK reset, original-value capture, TX power setting, and coexistence page configuration. Dynamic management calls IQK reset and TX power functions after thermal or link events. EFUSE parsing in `hw_common.c` uses channel-group helpers.

## Risks
Register-definition mistakes affect every later RF access. Channel mapping and power index conversion must match EFUSE table layout. RF locks are conditional on PCI, so bus-specific concurrency assumptions matter. Some helpers write calibration state directly and must be sequenced around scan, IQK, and dual-MAC mode.

## Test/Build Signals
Build requires all referenced register constants and RF/PHY structures. Runtime validation includes successful RF config, channel changes, scan without permanent DIG changes, TX power correctness across 2.4/5 GHz, successful IQK/LC calibration, and no RF read/write timeout symptoms.

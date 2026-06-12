# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.c

## Purpose
This file implements shared RTL8192C PHY/RF helper logic used by the rtlwifi 8192C-family PCI driver. It covers baseband register access, RF serial access, table-driven BB/RF setup delegation, transmit-power programming, bandwidth and channel switching, IQ/LC calibration, scan-time DIG pause/resume, and RF on/sleep transitions. Many functions are exported so chip-specific modules such as `rtl8192ce` can reuse the common calibration and power-control routines.

## Important APIs/Data Structures
Important exported APIs include `rtl92c_phy_query_bb_reg`, `rtl92c_phy_set_bb_reg`, `_rtl92c_phy_rf_serial_read`, `_rtl92c_phy_rf_serial_write`, `rtl92c_phy_rf_config`, `_rtl92c_phy_bb8192c_config_parafile`, `rtl92c_phy_set_txpower_level`, `rtl92c_phy_update_txpower_dbm`, `rtl92c_phy_set_bw_mode`, `rtl92c_phy_sw_chnl`, `rtl92c_phy_iq_calibrate`, `rtl92c_phy_lc_calibrate`, `rtl92c_phy_set_rfpath_switch`, `rtl92c_phy_set_io_cmd`, `rtl92ce_phy_set_rf_on`, and `_rtl92c_phy_set_rf_sleep`.

The code centers on `struct rtl_priv`, `struct rtl_phy`, `struct rtl_efuse`, `struct rtl_hal`, and `struct dig_t`. It also relies on per-path `struct bb_reg_def` entries initialized by `_rtl92c_phy_init_bb_rf_register_definition`, and on local `struct swchnlcmd` arrays that describe channel-switch command stages.

## Control Flow
Baseband register helpers read or write 32-bit MMIO registers and apply bit masks with `calculate_bit_shift`. RF serial helpers use `rtlphy->phyreg_def[rfpath]` to manipulate LSSI/HSSI BB registers, then read back RF data from the path-specific readback register.

PHY setup begins with chip-specific `rtlpriv->cfg->ops` callbacks. `_rtl92c_phy_bb8192c_config_parafile` calls the driver-provided BB table loader, applies 1T adjustments for `RF_1T2R`, records power-index page offsets when EFUSE autoload succeeded, loads the AGC table, and captures the CCK high-power flag. RF setup is delegated through `rtlpriv->cfg->ops->phy_rf6052_config`.

Transmit power starts from EFUSE tables for CCK and OFDM/HT indexes, stores the current visible index in `rtlphy`, then calls chip-specific RF6052 CCK/OFDM writers. The dBm conversion helpers translate between driver-facing dBm and hardware half-dB indexes, capped by `MAX_TXPWR_IDX_NMODE_92S`.

Channel switching is staged through pre-common, RF-dependent, and post-common command arrays. The active path writes `RF_CHNLBW` for every enabled RF path, updates cached `rtlphy->rfreg_chnlval`, then applies a UMC B-cut special RF setting. Bandwidth changes are guarded by `set_bwmode_inprogress` and call the chip-specific callback.

IQ calibration runs up to three trials, saves/restores ADDA and MAC registers, toggles PI mode when needed, performs path A and optional path B calibration, compares trial similarity, fills IQK matrices for selected candidates, and backs up BB calibration registers for later recovery. LC calibration and RF path switching dispatch to 1T/2T variants based on chip version.

## Dependencies
The file includes shared rtlwifi headers plus `rtl8192ce/reg.h` and `rtl8192ce/def.h` for register and version constants. It calls lower-level IO helpers such as `rtl_read_dword`, `rtl_write_dword`, `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, and `rtl_set_rfreg`. It depends on dynamic management routines in `dm_common.h` for DIG writes and tx-power tracking integration, and on firmware helpers only for deprecated firmware-RF serial stubs.

## Integration Points
`rtl8192ce/sw.c` exposes these functions through `rtl_hal_ops` for BB/RF register access, bandwidth switching, channel switching, RF power state, and RF6052 configuration. `rtl8192ce/phy.c` supplies the chip-specific table loaders and LC callback that common code invokes through `rtlpriv->cfg->ops`. `rtl8192ce/rf.c` supplies RF6052 CCK/OFDM power writers. Hardware init in `rtl8192ce/hw.c` calls the common MAC/BB/RF setup, IQK, tx-power tracking, and LC calibration sequence.

## Risks
The file performs many raw register writes with timing-sensitive `mdelay`/`udelay` delays; reordering or reducing delays can break hardware bring-up. RF access is only partly protected here; callers that query/set RF registers must use the chip-specific locking path when appropriate. Channel switching assumes 2.4 GHz channels 1 through 14, warning rather than rejecting illegal channels. The firmware RF serial read/write stubs intentionally warn and do nothing, so setting `rtlphy->rf_mode` to firmware operation would produce nonfunctional RF access. IQK code has dense magic constants and candidate-selection logic, making regressions hard to spot without real hardware.

## Test/Build Signals
Build coverage comes from compiling the `rtl8192c-common` object and its rtl8192ce consumers with `CONFIG_RTL8192CE`. Runtime signals include successful firmware/MAC/BB/RF initialization, channel changes without `illegal channel` warnings, stable association after bandwidth changes, tx-power updates after dynamic power changes, and absence of IQK/LC timeout logs. Useful smoke tests require RTL8192CE/RTL8188CE hardware because most behavior is register-side effects rather than pure logic.

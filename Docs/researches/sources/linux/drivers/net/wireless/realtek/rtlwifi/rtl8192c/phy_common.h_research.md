# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.h

## Purpose
This header defines the shared RTL8192C PHY interface used by chip-specific rtlwifi drivers. It provides constants for calibration, EFUSE layout offsets, channel switching, and RF path limits, plus data structures and prototypes for common BB/RF access, transmit-power control, channel/bandwidth switching, calibration, and RF power transitions.

## Important APIs/Data Structures
Key constants include command-array limits, IQK/APK register counts, EFUSE content offsets, `RTL92C_MAX_PATH_NUM`, and `LLT_LAST_ENTRY_OF_TX_PKT_BUFFER`. `enum swchnlcmd_id` names the staged channel-switch commands, while `struct swchnlcmd` stores a command id, two parameters, and a delay. `enum baseband_config_type` selects PHY register versus AGC table loads. `enum ra_offset_area` identifies power offset slots, and `enum antenna_path` describes antenna combinations.

The header also defines bitfield layouts for OFDM and CCK antenna selection and two compact EFUSE/power table structures: `struct efuse_contents` and `struct tx_power_struct`. The function prototypes expose common PHY operations and lower-level RF serial helpers to chip modules.

## Control Flow
The header itself has no runtime flow, but it describes the flow used by `phy_common.c`: initialize BB/RF register definitions, load BB/RF tables through chip callbacks, update transmit power from EFUSE-derived tables, execute staged channel-switch commands, run IQ/LC/AP calibration, and move RF between on and sleep states. It also establishes that some operations are dispatched through the per-device `rtl_hal_ops` table.

## Dependencies
This file requires rtlwifi/common type definitions already visible to includers, including `struct ieee80211_hw`, `enum radio_path`, `enum rf_pwrstate`, `enum io_type`, and wireless mode constants. The implementation-side constants match register names in `rtl8192ce/reg.h` and device-version constants in `rtl8192ce/def.h`.

## Integration Points
`rtl8192ce/phy.h` duplicates many declarations for the PCI-specific module, while `rtl8192ce/phy.c`, `rtl8192ce/rf.c`, and `rtl8192ce/hw.c` consume the shared function prototypes. The exported symbols from `phy_common.c` are used through direct calls and through `rtlpriv->cfg->ops` callbacks registered in `rtl8192ce/sw.c`.

## Risks
The header contains hardware ABI-like constants: changing EFUSE offsets, array limits, or register-count constants would corrupt calibration and tx-power interpretation. The declaration `rtl92c_phy_config_rf_with_feaderfile` appears misspelled and may be retained for compatibility with older code style; correcting it without auditing users could break builds. Several structures encode fixed-size arrays based on channel/path assumptions, so widening channel support would require coordinated changes.

## Test/Build Signals
The primary signal is successful compilation of both `rtl8192c-common` and `rtl8192ce` users with no prototype mismatches. Runtime validation is indirect: correct EFUSE parsing, tx-power setup, channel switching, and RF calibration depend on these constants matching the implementation and register tables.

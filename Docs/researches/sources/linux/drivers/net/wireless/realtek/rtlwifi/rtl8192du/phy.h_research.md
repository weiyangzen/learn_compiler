# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.h

## Purpose
This header declares the RTL8192DU PHY-facing API used by the local USB driver and the shared rtlwifi HAL. It is the public boundary for BB register access, MAC/BB/RF configuration, channel/bandwidth switching, calibration, RF power state, and PA bias initialization.

## Important APIs/Data Structures
- Register access: `rtl92du_phy_query_bb_reg()` and `rtl92du_phy_set_bb_reg()`.
- Initialization: `rtl92du_phy_mac_config()`, `rtl92du_phy_bb_config()`, `rtl92du_phy_rf_config()`, and `rtl92du_phy_config_rf_with_headerfile()`.
- Runtime PHY control: `rtl92du_phy_set_bw_mode()`, `rtl92du_phy_sw_chnl()`, `rtl92du_phy_set_rf_power_state()`, `rtl92du_phy_set_poweron()`, and `rtl92du_phy_check_poweroff()`.
- Calibration: `rtl92du_phy_lc_calibrate()`, `rtl92du_phy_iq_calibrate()`, `rtl92du_phy_reload_iqk_setting()`, `rtl92du_update_bbrf_configuration()`, and `rtl92du_phy_init_pa_bias()`.
- Types are imported transitively from rtlwifi headers, including `struct ieee80211_hw`, `enum nl80211_channel_type`, `enum rf_content`, `enum radio_path`, and `enum rf_pwrstate`.

## Control Flow
The header itself has no executable flow. Its declarations show that initialization normally proceeds through MAC, BB, then RF setup, followed by runtime bandwidth/channel switching and calibration callbacks invoked by the HAL.

## Dependencies
- Uses include guards only and assumes includers have already provided type declarations through rtlwifi/mac80211 headers.
- The `enum rf_content` and `enum radio_path` parameters tie this API to Realtek RF table selection, while `enum rf_pwrstate` ties it to rtlwifi power management.

## Integration Points
- `sw.c` references many functions here in `rtl8192du_hal_ops`.
- `rf.c` uses the RF table configuration declaration for RF6052 setup.
- `phy.c` is the implementation unit for all declarations in this header.

## Risks
- Because the header does not include type-provider headers itself, include order matters for any new consumer.
- Function signatures expose hardware-specific enums; changing them would ripple into HAL ops, RF setup, and common rtlwifi call sites.
- Boolean return values need consistent interpretation as success/failure across initialization callers.

## Test/Build Signals
- The primary signal is compile-time: all prototypes must match `phy.c` definitions and HAL callback signatures.
- Link-time failures would reveal missing implementations if the RTL8192DU object list changes.

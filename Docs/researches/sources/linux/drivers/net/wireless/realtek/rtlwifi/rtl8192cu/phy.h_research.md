# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.h

## Purpose
This header exposes RTL8192CU PHY operations while reusing the shared RTL8192CE PHY contract. It declares USB-variant functions for RF register access, table-based MAC/BB/RF configuration, bandwidth callback, LC calibration, and RF power-state control.

## Important APIs/Data Structures
Declared APIs include `rtl92cu_bb_block_on`, `rtl8192_phy_check_is_legal_rfpath`, `rtl92c_phy_set_io`, `_rtl92cu_phy_config_mac_with_headerfile`, `rtl92cu_phy_bb_config`, `rtl92cu_phy_query_rf_reg`, `rtl92cu_phy_set_rf_reg`, `rtl92cu_phy_mac_config`, `_rtl92cu_phy_config_bb_with_pgheaderfile`, `_rtl92cu_phy_lc_calibrate`, `_rtl92cu_phy_config_bb_with_headerfile`, `rtl92cu_phy_set_bw_mode_callback`, and `rtl92cu_phy_set_rf_power_state`.

## Control Flow
The header has no executable logic. It gives `hw.c`, `rf.c`, and `sw.c` access to the PHY bring-up and runtime control functions implemented in `phy.c`.

## Dependencies
The header includes `../rtl8192ce/phy.h` for shared RTL8192C PHY constants, enums, and helper declarations. The prototypes depend on `struct ieee80211_hw`, `enum radio_path`, and `enum rf_pwrstate`.

## Integration Points
`sw.c` registers several functions in the HAL ops table. `hw.c` invokes MAC/BB config, RF power, and calibration hooks during initialization. `rf.c` calls RF config helpers.

## Risks
The header bridges CE shared declarations into CU code, so shared-contract drift can affect USB builds. The leading underscore on some prototypes indicates implementation details that are nevertheless registered or used across files.

## Test/Build Signals
Build signals are successful compilation of `phy.c`, `hw.c`, `rf.c`, and `sw.c`. Runtime signals include RF register read/write, PHY table programming, channel-width changes, and RF power-state transitions.

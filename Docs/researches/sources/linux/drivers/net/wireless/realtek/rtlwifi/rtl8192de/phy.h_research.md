# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.h

## Purpose
`phy.h` is the local public contract for RTL8192DE PHY operations. It declares calibration constants, EEPROM/EFUSE offset constants, the staged software-channel command representation, and the PHY functions implemented by `phy.c` and consumed by the RTL8192DE PCI glue.

## Important APIs and Data Structures
The key data structure is `struct swchnlcmd`, which carries a command id plus two parameters and a millisecond delay. `enum swchnlcmd_id` defines command types for software channel switching, including end markers, TX power setup, port writes, and RF register writes. Public functions include BB register get/set, MAC/BB/RF config, RF header-table loading, bandwidth setting, software channel switching, RF power-state changes, power-on/power-off coordination, LC and IQ calibration, IQK reload, and BB/RF reconfiguration.

## Control Flow
The header does not execute control flow, but it shapes the flow in `phy.c`: channel changes are expressed as arrays of `struct swchnlcmd`; initialization callers invoke MAC, BB, and RF config functions; power-management callers use the RF power-state and power-on/off helpers; calibration callers use the LC/IQK functions.

## Dependencies
The declarations assume kernel and rtlwifi types such as `struct ieee80211_hw`, `enum radio_path`, `enum rf_content`, `enum nl80211_channel_type`, and `enum rf_pwrstate` are already visible through including translation units. The constants align with RTL8192D shared definitions and local calibration logic.

## Integration Points
`sw.c` wires many of these functions into `rtl_hal_ops`. `rf.c` depends on the RF table-loading declaration and power helper declarations via `rf.h`. Other local RTL8192DE files include this header to call PHY configuration and channel/power helpers.

## Risks
Because this header publishes hardware sequencing APIs, signature drift between the header and `phy.c` breaks builds. The misspelled prototype `rtl92c_phy_config_rf_with_feaderfile()` appears declared but not implemented in the listed files, so consumers should avoid relying on it unless another compilation unit supplies it. Channel command constants must remain synchronized with the switch in `phy.c`.

## Test and Build Signals
Compile-time success is the main signal: all users should see consistent function prototypes and enum values. Runtime signals come indirectly from successful channel switching, calibration callbacks, and RF power transitions through the ops table.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/phy.h

## Purpose
`phy.h` defines the RTL8192EE PHY public interface plus constants and small enums used by channel switching, transmit-power handling, baseband table loading, antenna diversity, IQK, APK, and RF power management.

## Important APIs/Data Structures
- Limits/constants: `MAX_TX_COUNT`, `MAX_POWER_INDEX`, command-table limits, IQK register counts, tolerance/delay values, and RF path counts.
- EFUSE calibration offsets: `CT_OFFSET_*` macros for MAC address, transmit-power indexes, channel plan, thermal meter, RF option, version, and customer ID.
- `enum swchnlcmd_id` and `struct swchnlcmd` define the staged software channel-switch command format.
- `enum baseband_config_type` selects PHY register versus AGC table configuration.
- `enum ant_div_type` names antenna-diversity modes.
- Function prototypes cover BB/RF access, MAC/BB/RF configuration, transmit power, scanning, bandwidth/channel switching, IQK/LCK calibration, RF path switching, RF table loading, IO commands, and RF power state.

## Control Flow
The header itself has no executable control flow. It provides the types that let `phy.c` build command arrays for channel switching, select which table type to load, and expose calibration/power-control entry points to `hw.c` and the broader rtlwifi stack.

## Dependencies
- Requires `struct ieee80211_hw`, `enum radio_path`, `enum nl80211_channel_type`, `enum io_type`, and `enum rf_pwrstate` from surrounding rtlwifi and kernel headers.
- Implemented by `phy.c`; one declared RF table loader is also invoked by `rf.c`.

## Integration Points
- Included by `hw.c` for initialization, channel access, IO command dispatch, and IQ calibration.
- Included by `rf.c` so RF6052 setup can call `rtl92ee_phy_config_rf_with_headerfile()`.
- Defines command and calibration constants that must match the table and EFUSE assumptions used in `phy.c` and `hw.c`.

## Risks
- The comment on `MAX_TX_COUNT` warns that changing it breaks EFUSE table parsing order.
- `RT_CANNOT_IO(hw)` is defined as `false`, which makes the call sites look guarded while providing no real runtime protection.
- Public constants encode hardware assumptions; altering them has wide effects across transmit power, calibration, and channel-switch behavior.

## Test/Build Signals
- Build failures catch mismatches between prototypes here and definitions in `phy.c`.
- The warning comments around `MAX_TX_COUNT` and debug-oriented constants act as maintenance signals for EFUSE and calibration-sensitive code.

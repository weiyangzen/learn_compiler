# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.h

## Purpose
`phy.h` defines the RTL8188EE PHY/RF public API, calibration constants, EFUSE/TX-power data layouts, channel-switch command structures, antenna path enums, and antenna-diversity mode identifiers used by `phy.c`, `hw.c`, and `dm.c`.

## Important APIs and Data Structures
- Public functions cover BB/RF register query/set, MAC/BB/RF configuration, original register capture, TX power get/set, scan backup/restore, bandwidth/channel switching, IQK/LCK, RF path switching, RF table configuration, IO command dispatch, and RF power-state changes.
- `struct swchnlcmd` represents staged channel-switch operations with command ID, parameters, and delay.
- `struct efuse_contents` and `struct tx_power_struct` describe packed calibration/power data shapes.
- `struct r_antenna_select_ofdm` and `struct r_antenna_select_cck` model antenna-selection register fields.
- Enums describe BB table type, hardware block, RA offset area, antenna path bitmap, and antenna-diversity mode.

## Control Flow
- The header has no executable control flow, but `struct swchnlcmd` and `enum swchnlcmd_id` directly drive the staged channel-switch interpreter in `phy.c`.
- Constants such as IQK register counts, retry limits, and EFUSE offsets determine calibration and parsing loops.

## Dependencies
- Requires `struct ieee80211_hw`, `enum radio_path`, `enum nl80211_channel_type`, `enum io_type`, `enum rf_pwrstate`, and wireless mode/channel constants from rtlwifi/mac80211 headers.
- Uses `CHANNEL_MAX_NUMBER` and RF path constants from peer driver definitions.

## Integration Points
- Included by `phy.c`, `hw.c`, and `dm.c`.
- EFUSE offsets and TX-power structures align with adapter-info parsing in `hw.c`.
- Antenna-diversity enum values align with EFUSE interpretation and DM antenna setup.

## Risks
- `RT_CANNOT_IO(hw)` is defined as `false`, which removes a potential guard from register-access helpers.
- `IQK_ADDA_REG_NUM` is defined twice with the same value, a minor maintenance hazard.
- Some structures and constants retain RTL92C naming, while this driver is RTL8188EE-specific.
- Fixed array sizes must remain consistent with EFUSE data and table layouts; mismatch can corrupt power calculations.

## Test/Build Signals
- Compile-time signals include prototype consistency with `phy.c` and availability of dependent enums/types.
- Runtime signals come through PHY behavior: successful table config, channel switch, TX power setting, and calibrations.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.h

## Purpose
This header defines RTL8723BE PHY constants, EFUSE offsets, calibration dimensions, antenna-diversity types, baseband config modes, and the public PHY/RF function interface.

## Important APIs/data structures
- TX power and EFUSE constants include `MAX_TX_COUNT`, `TX_1S` through `TX_4S`, `MAX_POWER_INDEX`, and offsets for MAC address, CCK/HT power indexes, channel plan, thermal meter, RF option, version, and customer ID.
- Command/call limits include pre/RF/post channel-switch command counts and RF sleep wait limits.
- Calibration constants include IQK ADDA/BB/MAC register counts, tolerance, delay, index mapping, APK dimensions, path count, and RF path count.
- `enum baseband_config_type` selects PHY register versus AGC table configuration.
- `enum ant_div_type` identifies hardware/software antenna-diversity modes.
- Public prototypes expose RF access, MAC/BB/RF config, TX power, scan backup, bandwidth/channel switching, IQK/LCK, RF path switching, RF header config, IO commands, and RF power state changes.

## Control flow
The header has no runtime flow. It defines constants that constrain loops, EFUSE parsing, channel-switch command arrays, and calibration routines implemented in `phy.c`.

## Dependencies
The prototypes require `struct ieee80211_hw`, `enum radio_path`, `enum nl80211_channel_type`, `enum io_type`, and `enum rf_pwrstate` from rtlwifi/mac80211 headers. The constants rely on shared RTL8723 register and power table conventions.

## Integration points
`hw.c` uses this API for hardware initialization, channel access, power state, and calibration. `dm.c` uses TX power and calibration entry points during dynamic thermal management. `rf.c` and shared PHY code use matching constants and RF path semantics.

## Risks
The comment on `MAX_TX_COUNT` warns that changing it breaks EFUSE table read sequencing. Duplicate `IQK_ADDA_REG_NUM` definitions with the same value are harmless but noisy. EFUSE offsets and calibration dimensions are hardware ABI values, so edits can silently corrupt power or calibration behavior.

## Test/build signals
Compilation validates API compatibility with `phy.c`, `hw.c`, and `dm.c`. Runtime validation includes correct EFUSE TX power extraction, successful PHY/RF setup, stable channel/bandwidth switching, and calibration success.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.h

## Purpose

`phy.h` is the local PHY interface contract for the RTL8821AE/RTL8812AE driver. It defines PHY constants, efuse/power data layouts, antenna command structures, enumerations used by channel switching and configuration, and prototypes for the implementation in `phy.c`.

## Important APIs and Data Structures

- PHY sizing and calibration constants include `MAX_TX_COUNT`, `MAX_POWER_INDEX`, command-count limits, IQK/APK register counts, `RF6052_MAX_PATH`, `RTL8821AE_MAX_PATH_NUM`, and `TARGET_CHNL_NUM_2G_5G_8812`.
- `enum swchnlcmd_id` and `struct swchnlcmd` describe a command format for channel-switch operations: command id, two parameters, and delay. The current `phy.c` channel-switch code does not build explicit arrays of this type, but the definitions remain part of the local interface.
- `enum hw90_block_e`, `enum baseband_config_type`, and `enum ra_offset_area` classify hardware blocks, BB table types, and rate-adaptive power offset areas.
- `enum antenna_path`, `struct r_antenna_select_ofdm`, and `struct r_antenna_select_cck` describe antenna path selection and packed OFDM/CCK antenna selector fields.
- `struct efuse_contents` maps raw customer/efuse contents including MAC address, CCK/HT transmit-power indexes, power diffs, channel plan, thermal meter, RF options, version, OEM id, and regulatory mode.
- `struct tx_power_struct` stores per-path/per-channel transmit-power tables, group power values, power group count, and original MCS offsets.
- `enum _ANT_DIV_TYPE` names antenna-diversity modes such as no diversity, combo TX/RX hardware diversity, fixed hardware diversity, smart diversity, and software diversity.
- Prototypes expose BB/RF register access, MAC/BB/RF configuration, band/channel/bandwidth switching, transmit-power programming, scan backup/restore, IQK/LC calibration, and RF path switching.

## Control Flow

The header does not execute logic, but it defines the call surface used by the RTL8821AE hardware operations. Bring-up code calls MAC, BB, and RF config prototypes; channel-management code calls wireless-band, bandwidth, and software-channel switching prototypes; dynamic management and thermal tracking call IQ calibration and transmit-power programming; antenna or board setup can call RF path switching.

`BASEBAND_CONFIG_PHY_REG` and `BASEBAND_CONFIG_AGC_TAB` select which generated BB table is applied by `phy.c`. `MAX_POWER_INDEX` is used as both a clamp and a sentinel for no configured power limit. `RTL8821AE_MAX_PATH_NUM` and `CHANNEL_MAX_NUMBER` size transmit-power arrays that are consumed by efuse parsing and TX power calculation code.

## Dependencies

- The header relies on external types and constants provided by included kernel/driver headers through compilation units that include it: `struct ieee80211_hw`, `enum radio_path`, `enum nl80211_channel_type`, `enum wireless_mode`, `ETH_ALEN`, `CHANNEL_MAX_NUMBER`, and related rate/RF definitions.
- It uses bitfield and integer types such as `u8` and `u32`.
- The implementation dependency is primarily `phy.c`, which fulfills most prototypes, with `rf.c` participating through RF6052 functions called by `phy.c`.

## Integration Points

- `phy.c` includes this header to align public functions and constants.
- Other RTL8821AE files can include it to call hardware PHY operations without knowing the implementation details.
- The efuse and TX power structures bridge lower-level efuse contents with PHY transmit-power tables used during initialization and channel changes.
- Antenna selection definitions integrate with BB/RF path programming and antenna diversity decisions elsewhere in the driver.

## Risks

- Several constants define fixed table dimensions. Changing `MAX_TX_COUNT`, path counts, or channel limits can desynchronize efuse parsing and power-table indexing.
- The comment on `MAX_TX_COUNT` explicitly warns it must remain 4 or efuse-table reads become incorrect.
- Duplicate definitions appear for `IQK_ADDA_REG_NUM`; such duplication is benign only while both values are identical.
- Packed bitfield structs depend on compiler layout expectations and should be used carefully for hardware register interpretation.
- Prototype drift between this header and `phy.c` would be caught by builds but can affect other modules if signatures are changed.

## Test/Build Signals

- A successful module build verifies that all prototypes match implementations and that all external enum/type dependencies are visible through the include graph.
- Runtime signals are indirect: successful BB/RF configuration, channel switching, transmit-power setup, and calibration indicate these declarations still match the implementation contract.
- Static review should check that dimension constants match table definitions and efuse array sizes used by the rest of the driver.

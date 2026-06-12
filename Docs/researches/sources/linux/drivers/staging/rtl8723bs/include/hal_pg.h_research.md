# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_pg.h

## Purpose
Describes EFUSE/EEPROM programmed-data layout constants for RTL8723B power-gain information, especially 2.4 GHz TX power tables and board/customer defaults.

## Important APIs/Data Structures
The central data structure is `struct TxPowerInfo24G`, which holds base CCK and BW40 indexes per RF path/channel group plus per-TX-count differential tables for CCK, OFDM, BW20, and BW40. Key constants include `MAX_TX_COUNT`, `TX_PWR_BY_RATE_NUM_RATE`, `MAX_RF_PATH_NUM`, `MAX_CHNL_GROUP_24G`, EEPROM offsets such as `EEPROM_TX_PWR_INX_8723B`, `EEPROM_MAC_ADDR_8723BS`, and default calibration values such as `EEPROM_Default_ThermalMeter_8723B` and `EEPROM_Default_CrystalCap_8723B`.

## Control Flow
The header contains no executable flow. Its constants are consumed by EFUSE parsing and HAL default initialization: raw PROM content is indexed by these offsets, copied into power-table structures, and later used by PHY transmit-power calculation.

## Dependencies
Depends on fixed-width driver integer aliases (`u8`, `s8`) and bit/array conventions used throughout the Realtek driver. It is conceptually paired with `rtw_eeprom.h`, `rtw_efuse.h`, `rtl8723b_hal.h`, and `hal_phy_cfg.h`.

## Integration Points
Feeds `Hal_EfuseParseTxPowerInfo_8723B`, channel-plan parsing, MAC address parsing, and PHY TX power programming. The `BT_RTL8723B` enum value links the programmed data to Bluetooth coexistence identification.

## Risks
Array dimensions and EEPROM offsets must match the silicon EFUSE map exactly. The comment on `MAX_TX_COUNT` warns that changing it breaks EFUSE table reading order. Default values can mask autoload failures, so reports should distinguish parsed content from fallback defaults.

## Test/Build Signals
Build coverage verifies structure dimensions and macros. Runtime validation should compare parsed MAC address, channel plan, crystal cap, thermal meter, and TX power indexes against known board data or EFUSE dumps.

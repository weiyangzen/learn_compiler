# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_efuse.h

## Purpose
Defines EFUSE map sizes, packet structure, fake EFUSE storage, and EFUSE read/shadow-map APIs for Wi-Fi and Bluetooth regions.

## Important APIs/Data Structures
Important constants include `PGPKT_DATA_SIZE`, `EFUSE_WIFI`, `EFUSE_BT`, EFUSE query type enum, `EFUSE_MAX_MAP_LEN`, `EFUSE_MAX_HW_SIZE`, `EFUSE_MAX_SECTION_BASE`, BT EFUSE sizes, bank counts, and word units. Macros identify extended headers, disabled words, and header offsets. `struct pgpkt_struct` stores section offset, word enable mask, 8-byte data, and word count. `struct efuse_hal` stores fake Wi-Fi EFUSE data, BT EFUSE used bytes/percentage/content/maps, and fake BT EFUSE maps. APIs include `Efuse_CalculateWordCnts`, `efuse_OneByteRead`, `EFUSE_Read1Byte`, `EFUSE_ShadowMapUpdate`, `EFUSE_ShadowRead`, `Rtw_Hal_ReadMACAddrFromFile`, and `Rtw_Hal_readPGDataFromConfigFile`.

## Control Flow
Startup reads EFUSE bytes, interprets packet headers/word enables, updates a shadow map, and later HAL parsing reads fields from that shadow. Fake EFUSE buffers support test/config-file flows without burning hardware EFUSE.

## Dependencies
Depends on `struct adapter` and driver integer aliases. Integrates with EEPROM storage in `rtw_eeprom.h` and 8723B EFUSE constants in `rtl8723b_hal.h`.

## Integration Points
Feeds HAL PG data parsing, MAC address loading, TX power calibration, BT coexistence data, and channel/customer defaults.

## Risks
EFUSE is one-time programmable hardware; write-side code outside this header must be extremely careful. Header parsing is bit-level and length-limited. Fake maps can diverge from real hardware if not clearly separated.

## Test/Build Signals
Runtime signals include successful shadow-map update, consistent used-byte counts, valid MAC/PG data reads, and safe behavior when config-file loading fails.

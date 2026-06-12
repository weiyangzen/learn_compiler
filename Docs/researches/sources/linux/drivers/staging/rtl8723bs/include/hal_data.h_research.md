# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_data.h

## Purpose
This header defines the RTL8723BS HAL private state stored behind `adapter->HalData`. It aggregates chip identity, firmware versions, current PHY channel/bandwidth, efuse/EEPROM data, Tx power tables, RF/antenna configuration, dynamic-management state, beacon register shadows, SDIO queue/FIFO status, ODM state, BT coexistence state, and interrupt masks.

## Important APIs and Data Structures
Important enums include `rt_multi_func`, `rt_polarity_ctl`, `rt_regulator_mode`, and `rt_ampdu_burst`. `struct dm_priv` stores dynamic-management state such as smoothed RSSI/PWDB, thermal and Tx power tracking fields, IQK backups, power indexes, and initial data rates. `struct hal_com_data` is the main HAL state and includes `struct hal_version VersionID`, firmware fields, current channel/BW fields, EEPROM and efuse fields, 2.4 GHz Tx power base/diff/limit tables, RF path and board fields, channel/bandwidth flags, beacon and H2C register shadows, antenna selection, power-down and MAC power-control flags, SDIO TX free-page/OQT/RX FIFO state, `struct dm_priv`, `struct dm_odm_t`, `struct bt_coexist`, and system interrupt fields. Macros include `GET_HAL_DATA()`, `GET_HAL_RFPATH_NUM()`, and `RT_GetInterfaceSelection()`.

## Control Flow
The header has no executable flow. Runtime files allocate and initialize this state, then pass it across HAL subsystems. Firmware download fills firmware version fields, chip detection fills `VersionID` and multi-function fields, efuse parsing fills board/power/channel/BT fields, PHY code updates current channel/BW and power settings, SDIO code updates FIFO/free-page/interrupt fields, and TX/RX code consumes descriptor/rate/RX configuration state.

## Dependencies
The header includes `odm_precomp.h`, `hal_btcoex.h`, and `hal_sdio.h`, and relies on many driver constants such as RF paths, channel widths, Tx power dimensions, SDIO queue counts, and ODM types. It is reached through `drv_types.h` and HAL includes.

## Integration Points
All listed C files use `GET_HAL_DATA()`. `rtl8723b_hal_init.c` fills firmware, efuse, Tx power, beacon, RA, and descriptor-related fields. `rtl8723b_phycfg.c` uses PHY register definitions, current channel/BW, Tx power, RF cache, and ODM state. `rtl8723b_rf6052.c` uses RF path definitions and RF channel cache. `rtl8723bs_recv.c` uses `ReceiveConfig` and ODM. `rtl8723bs_xmit.c` uses SDIO free-page/OQT fields and initial data rates. `sdio_halinit.c` initializes most fields during bring-up. `sdio_ops.c` updates interrupt and FIFO status.

## Risks
This structure is broad shared mutable state, so initialization order and locking matter. SDIO free-page arrays have a lock, but many other fields are updated without local synchronization. Table dimensions must match the parsing and PHY code. Register shadow fields must remain synchronized with hardware writes. Because `adapter->HalData` is a `void *`, incorrect allocation size or casting would be catastrophic.

## Test and Build Signals
Build signals include all embedded ODM, BT coexistence, SDIO, RF, and Tx power types resolving. Runtime signals include non-NULL `adapter->HalData`, correct default initialization, valid chip/firmware/efuse fields, stable channel/BW state, accurate SDIO free-page/OQT counters, working BT coexistence state, and correct cleanup through HAL data deinit.

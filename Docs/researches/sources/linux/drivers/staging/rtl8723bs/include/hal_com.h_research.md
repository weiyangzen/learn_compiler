# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_com.h

## Purpose
This header defines common HAL constants and function prototypes shared by RTL8723BS HAL files. It includes rate descriptor IDs, firmware download page size, transmit queue selectors, page-count helpers, channel plan helpers, C2H helpers, pipe mapping, hardware-register dispatch, HAL definition queries, and ODM variable access.

## Important APIs and Data Structures
Important constants include `DESC_RATE*`, `HDATA_RATE()`, `MAX_DLFW_PAGE_SIZE`, `TX_SELE_HQ`, `TX_SELE_LQ`, `TX_SELE_NQ`, `TX_SELE_EQ`, `PageNum_128()`, and `HWSET_MAX_SIZE`. Declared APIs include `rtw_hal_data_init()`, `rtw_hal_data_deinit()`, `dump_chip_info()`, `hal_com_config_channel_plan()`, `HAL_IsLegalChannel()`, `MRateToHwRate()`, `HwRateToMRate()`, `HalSetBrateCfg()`, `Hal_MappingOutPipe()`, `hal_init_macaddr()`, `rtw_init_hal_com_default_value()`, `c2h_evt_clear()`, `c2h_evt_read_88xx()`, `rtw_get_mgntframe_raid()`, `rtw_hal_update_sta_rate_mask()`, `SetHwReg()`, `GetHwReg()`, `rtw_hal_check_rxfifo_full()`, `GetHalDefVar()`, `GetU1ByteIntegerFromStringInDecimal()`, `rtw_bb_rf_gain_offset()`, and `SetHalODMVar()`.

## Control Flow
The header has no implementation, but it defines the common fallbacks used by chip-specific code. RTL8723B-specific hardware-variable functions handle their own cases, then fall back to `SetHwReg()`, `GetHwReg()`, or `GetHalDefVar()` for common variables. Rate conversion and basic-rate helpers are used when constructing descriptors and programming response rates.

## Dependencies
The header includes `HalVerDef.h`, `hal_pg.h`, `hal_phy.h`, `hal_phy_reg.h`, `hal_com_reg.h`, and `hal_com_phycfg.h`. It is included by `drv_types.h` and therefore becomes part of the central driver include chain.

## Integration Points
`rtl8723b_hal_init.c` uses descriptor rate constants, firmware page size, channel plan, legal channel, rate conversion, basic-rate config, chip-info dump, common C2H handling, and common fallback register handlers. `sdio_halinit.c` uses TX queue selectors, pipe mapping, and MAC address initialization. `rtl8723bs_xmit.c` relies on rate conversion through descriptor-building code.

## Risks
Common prototypes must match chip-specific callers and implementations. Queue selector constants determine SDIO endpoint/page allocation, so incorrect values break TX routing. `HDATA_RATE()` is a large nested macro and should remain debug/display-only. Firmware page size must match the firmware download hardware paging scheme.

## Test and Build Signals
Build signals include all declared common helpers resolving at link time. Runtime signals include correct firmware paging, legal channel validation, basic rate programming, pipe mapping, common hardware-variable fallbacks, and rate IDs in descriptors matching hardware expectations.

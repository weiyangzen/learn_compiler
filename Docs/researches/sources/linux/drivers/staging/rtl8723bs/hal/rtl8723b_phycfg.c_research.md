# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723b_phycfg.c

## Purpose
This file implements RTL8723B PHY configuration and runtime PHY control. It provides BB/RF register accessors, initializes MAC/BB/RF parameter tables, configures Tx power, switches channel and bandwidth, and coordinates RF bandwidth programming with the RF6052 helper.

## Important APIs and Data Structures
Important entry points are `PHY_QueryBBReg_8723B()`, `PHY_SetBBReg_8723B()`, `PHY_QueryRFReg_8723B()`, `PHY_SetRFReg_8723B()`, `PHY_MACConfig8723B()`, `PHY_BBConfig8723B()`, `PHY_RFConfig8723B()`, `PHY_SetTxPowerIndex()`, `PHY_GetTxPowerIndex()`, `PHY_SetTxPowerLevel8723B()`, `PHY_SwChnl8723B()`, and `PHY_SetSwChnlBWMode8723B()`. The file uses `struct hal_com_data`, especially `PHYRegDef[]`, `CurrentChannel`, `CurrentChannelBW`, secondary-channel fields, RF path fields, ODM data, and registry power-control settings.

## Control Flow
BB register reads and writes calculate a shift from the requested bitmask, mask the register value, and use `rtw_read32()`/`rtw_write32()`. RF reads program HSSI read address fields, pulse the LSSI read edge, wait, then read either PI or LSSI readback registers. RF writes combine the offset and 20-bit data into the path LSSI register. Initialization first assigns RTL8723B RF path register offsets, enables BB/RF clocks and resets, configures ODM MAC, BB, power-by-rate, power-limit, and AGC tables, then configures RF6052 and performs LCK. Channel/bandwidth changes set pending flags, update `hal_com_data`, program channel RF registers, update BB bandwidth/subchannel registers, call `PHY_RF6052SetBandwidth8723B()`, and refresh Tx power.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, PHY register aliases from `Hal8192CPhyReg.h`, common PHY contracts from `hal_com_phycfg.h`, SDIO/MAC register constants, ODM configuration loaders, RF6052 configuration, and generic helpers such as `HAL_IsLegalChannel()` and the Tx power by-rate/limit functions declared in the listed headers.

## Integration Points
`sdio_halinit.c` calls `PHY_MACConfig8723B()`, `PHY_BBConfig8723B()`, and `PHY_RFConfig8723B()` during full hardware initialization, then uses generic HAL channel/bandwidth operations that land in `PHY_SetSwChnlBWMode8723B()`. Tx descriptor code in `rtl8723b_hal_init.c` depends on the current channel-width fields maintained here. RF6052 bandwidth programming is delegated to `rtl8723b_rf6052.c`.

## Risks
RF serial access is timing sensitive and uses hard-coded delays. The RF path register array must be initialized before any RF read/write. Channel switching updates cached state before hardware programming and rolls it back only when the adapter is stopped or removed. Power-index calculation combines base power, by-rate delta, regulatory limit, and tracking offset; errors can violate regulatory limits or reduce connectivity. The file writes both RF paths in some channel paths even though RF6052 configuration sets `NumTotalRFPath` to one.

## Test and Build Signals
Build signals include valid definitions for all PHY registers, RF paths, ODM config selectors, and Tx power helpers. Runtime signals include successful MAC/BB/RF config return codes during `rtl8723bs_hal_init()`, valid `RfRegChnlVal` cache reads, successful channel changes to legal 2.4 GHz channels, correct 20/40 MHz secondary-channel behavior, and expected Tx power index programming for CCK, OFDM, and MCS rates.

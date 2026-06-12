# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_phy_cfg.h

## Purpose
Declares the RTL8723B PHY configuration entry points for BB, RF, MAC, transmit power, channel selection, and channel bandwidth mode.

## Important APIs/Data Structures
Core functions are `PHY_QueryBBReg_8723B`, `PHY_SetBBReg_8723B`, `PHY_QueryRFReg_8723B`, `PHY_SetRFReg_8723B`, `PHY_BBConfig8723B`, `PHY_RFConfig8723B`, `PHY_MACConfig8723B`, `PHY_SetTxPowerIndex`, `PHY_GetTxPowerIndex`, `PHY_SetTxPowerLevel8723B`, `PHY_SwChnl8723B`, and `PHY_SetSwChnlBWMode8723B`. Constants such as `LOOP_LIMIT`, `MAX_STALL_TIME`, `MAX_TXPWR_IDX_NMODE_92S`, and `MAX_AGGR_NUM` bound polling, power-index, and aggregation behavior.

## Control Flow
HAL initialization configures MAC, BB, and RF blocks, then later runtime MLME or HAL channel changes call TX-power and channel/bandwidth routines. Register query/set helpers perform masked BB/RF access and are exposed through generic HAL macros in `hal_intf.h`.

## Dependencies
Uses `struct adapter`, `enum channel_width`, and driver integer aliases. It integrates with `hal_phy.h`, `hal_phy_reg.h`, `rtl8723b_rf.h`, and `rtl8723b_hal.h`.

## Integration Points
The exported functions are the PHY implementation behind generic `rtw_hal_read_bbreg`, `rtw_hal_write_bbreg`, `rtw_hal_read_rfreg`, and channel APIs. TX power functions consume EFUSE-derived calibration data from `hal_pg.h` and `rtw_efuse.h`.

## Risks
Raw register mask operations are sensitive to endian, mask, and offset mistakes. Channel/bandwidth changes affect regulatory compliance and link stability. The constants indicate polling and reset limits; exceeding them likely signals hardware readiness issues.

## Test/Build Signals
Build must resolve every declared RTL8723B PHY function. Runtime signals include successful BB/RF config during `rtw_hal_init`, stable channel switch during scan/join, and expected TX power indexes for each channel.

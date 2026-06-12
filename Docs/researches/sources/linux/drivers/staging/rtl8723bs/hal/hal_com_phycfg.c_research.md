# Research: sources/linux/drivers/staging/rtl8723bs/hal/hal_com_phycfg.c

## Purpose
Maintains transmit-power-by-rate and regulatory transmit power limit tables for RTL8723BS, then converts those tables into per-rate power indexes written by lower PHY helpers.

## Important APIs/Data Structures
Important APIs include `PHY_GetTxPowerByRateBase`, `PHY_InitTxPowerByRate`, `PHY_StoreTxPowerByRate`, `PHY_TxPowerByRateConfiguration`, `PHY_GetTxPowerIndexBase`, `PHY_GetTxPowerTrackingOffset`, `PHY_GetRateIndexOfTxPowerByRate`, `PHY_GetTxPowerByRate`, `PHY_SetTxPowerByRate`, `PHY_SetTxPowerLevelByPath`, `phy_get_tx_pwr_lmt`, `PHY_ConvertTxPowerLimitToPowerIndex`, `PHY_InitTxPowerLimit`, `PHY_SetTxPowerLimit`, and `Hal_ChannelPlanToRegulation`. State lives in `struct hal_com_data` arrays such as `TxPwrByRateOffset`, `TxPwrByRateBase2_4G`, and `TxPwrLimit_2_4G`.

## Control Flow
Header-provided PHY power entries are decoded by register address and bitmask into rate indexes. Exact dBm values are stored, base values are captured for CCK/OFDM/HT, and values are converted into section-relative offsets. Runtime TX power setup computes a base from EEPROM channel tables, adds bandwidth/rate-section deltas, applies tracking offsets, and queries regulatory limits when enabled.

## Dependencies
Includes `drv_types.h`, `hal_data.h`, Linux string/kernel headers, and relies on MGN rate constants, RF path constants, channel-width enums, registry power controls, and helper writers such as `PHY_SetTxPowerIndex` defined outside this file.

## Integration Points
`odm_RegConfig8723B.c` calls `PHY_StoreTxPowerByRate` and `PHY_SetTxPowerLimit` while parsing hardware image tables. `hal_intf.c` channel and bandwidth changes eventually use these values when setting hardware power indexes.

## Risks
`phy_get_tx_pwr_lmt` computes `channel = phy_GetChannelIndexOfTxPowerLimit(channel)` but leaves `idx_channel` at `-1`, causing the guard to return `MAX_POWER_INDEX`; that appears to disable effective limit lookup. String parsing in `PHY_SetTxPowerLimit` assumes valid ASCII numeric channel/limit data.

## Test/Build Signals
Build checks should validate rate constants and table dimensions. Behavioral tests should verify by-rate offsets after PHY_REG_PG parsing, channel-plan-to-regulation mapping, and that a configured power limit actually lowers the computed power index.

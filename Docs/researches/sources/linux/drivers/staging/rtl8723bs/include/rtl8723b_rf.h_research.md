# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_rf.h

## Purpose
Declares RTL8723B RF6052 radio configuration and bandwidth-setting functions.

## Important APIs/Data Structures
Functions are `PHY_RF6052_Config8723B` and `PHY_RF6052SetBandwidth8723B`. The bandwidth API takes `enum channel_width`.

## Control Flow
During PHY/RF initialization, `PHY_RF6052_Config8723B` programs RF path defaults. When channel bandwidth changes, `PHY_RF6052SetBandwidth8723B` applies the RF-side bandwidth setting after or alongside BB configuration.

## Dependencies
Depends on `struct adapter` and `enum channel_width` from the RF/PHY common headers.

## Integration Points
Called from `PHY_RFConfig8723B` and channel/bandwidth control in `hal_phy_cfg.h`; exposed through the RTL8723B HAL aggregate header.

## Risks
RF configuration is hardware-critical and not self-describing here. Wrong bandwidth state can produce link failures or regulatory issues. The header does not declare validation of unsupported widths.

## Test/Build Signals
Runtime signals include successful RF configuration at init and stable throughput/RSSI after switching between 20/40 MHz modes when supported.

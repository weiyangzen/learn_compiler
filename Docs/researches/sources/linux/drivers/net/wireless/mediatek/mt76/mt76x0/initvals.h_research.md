# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/initvals.h

## Purpose
This header provides BBP bandwidth/band switch register values for MT76x0 channel setup and BBP initialization.

## Important APIs/data structures
The key data structure is `mt76x0_bbp_switch_tab[]`, an array of `struct mt76x0_bbp_switch_item`. Each item combines a `struct mt76_reg_pair` with a `bw_band` mask made from `RF_G_BAND`, `RF_A_BAND`, and `RF_BW_*` constants.

## Control flow
There is no executable control flow in this header. Consumers iterate the table and apply entries whose mask matches the requested RF band and bandwidth. During BBP init, the common code applies entries matching 2 GHz 20 MHz defaults. During channel changes, PHY code applies entries matching the active RF band and width, with special AGC gain adjustment for `MT_BBP(AGC, 8)`.

## Dependencies
This header depends on `phy.h` for `struct mt76x0_bbp_switch_item` and RF band/bandwidth bit definitions, and on mt76 register definitions for `MT_BBP(...)` addresses.

## Integration points
`init.c` includes this file for default BBP setup in `mt76x0_init_bbp()`. `phy.c` includes it for channel-specific BBP switching in `mt76x0_phy_set_chan_bbp_params()`.

## Risks
Table values are hardware calibration constants. Incorrect masks can apply a value on the wrong band or bandwidth, while incorrect register/value pairs can degrade sensitivity, bandwidth operation, or channel stability. Since the table is static data, most mistakes compile cleanly and appear only as RF performance or association failures.

## Test/build signals
Build validation is include-level only. Runtime signals include successful channel changes across 2 GHz/5 GHz and 20/40/80 MHz widths, stable AGC/RSSI behavior, and no BBP readiness or calibration failures after table application.

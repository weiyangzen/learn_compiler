# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.h

## Purpose
This header declares RTL8192CE RF6052 radio operations and basic RF limits.

## Important APIs/Data Structures
It defines `RF6052_MAX_TX_PWR` as `0x3F` and `RF6052_MAX_PATH` as `2`. It declares bandwidth, CCK tx-power, OFDM tx-power, and RF configuration functions implemented in `rf.c`.

## Control Flow
The header has no runtime flow. The declared functions are invoked during RF setup, channel/bandwidth changes, and transmit-power updates.

## Dependencies
The declarations depend on `struct ieee80211_hw` and fixed-width integer types being visible to includers. Implementations depend on PHY state, EFUSE tx-power data, and register definitions.

## Integration Points
`sw.c` registers these functions in `rtl_hal_ops`. `phy.c` calls the bandwidth function during bandwidth changes. Shared `phy_common.c` calls the tx-power and RF config callbacks through the ops table.

## Risks
The max power/path constants are hardware assumptions used by tx-power clamping and RF path loops. Changing prototypes or constants without matching `rf.c`, `phy_common.c`, and `sw.c` would break build or hardware behavior.

## Test/Build Signals
Compilation validates declaration consistency. Runtime validation comes from successful RF6052 config, channel/bandwidth changes, and tx-power programming under normal and scan states.

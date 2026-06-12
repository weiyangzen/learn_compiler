# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.h

## Purpose
`rf.h` is the local RTL8192DE RF configuration interface. It exposes RF6052 radio setup and companion-PHY power helpers to `phy.c` and other local code.

## Important APIs and Data Structures
The public functions are `rtl92d_phy_rf6052_config()`, `rtl92d_phy_enable_anotherphy()`, and `rtl92d_phy_powerdown_anotherphy()`. There are no local structures in this header; the APIs operate on `struct ieee80211_hw` and a boolean selecting the peer-MAC direction.

## Control Flow
The header only declares operations. Runtime flow is implemented in `rf.c`: callers enable a peer PHY before cross-PHY RF writes, configure RF6052 paths, and power down the peer PHY when appropriate.

## Dependencies
The declarations require `struct ieee80211_hw` and `bool` to be available from includers. Implementations depend on the local PHY register and DBI mechanisms.

## Integration Points
`phy.c` includes this header to call RF6052 setup and peer-PHY helpers during RF configuration, band switching, channel setting, LCK reload, and BB/RF updates. `rf.c` includes it to validate its exported definitions.

## Risks
This header is small, but the boolean argument name `bmac0` is semantically important: callers must pass the direction expected by `rf.c` or DBI writes will target the wrong companion MAC/PHY. Prototype drift will break RTL8192DE PHY compilation.

## Test and Build Signals
Successful compilation of `rf.c` and `phy.c` is the primary signal. Runtime validation is indirect through RF initialization and dual-MAC band operation.

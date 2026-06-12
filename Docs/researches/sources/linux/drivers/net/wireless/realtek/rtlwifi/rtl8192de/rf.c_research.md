# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/rf.c

## Purpose
`rf.c` configures RTL8192DE RF6052 radio paths and provides helper routines for temporarily powering or accessing the companion PHY in dual-MAC/dual-PHY mode. It is the RF bring-up bridge between generic PHY sequencing and the local radio table loader in `phy.c`.

## Important APIs and Data Structures
The exported APIs are `rtl92d_phy_enable_anotherphy()`, `rtl92d_phy_powerdown_anotherphy()`, and `rtl92d_phy_rf6052_config()`. Important state lives in `struct rtl_hal` flags `during_mac0init_radiob` and `during_mac1init_radioa`, MAC power bits (`MAC0_ON`, `MAC1_ON`), DBI direction bits, `rtlphy->num_total_rfpath`, and per-path `struct bb_reg_def` entries.

## Control Flow
`rtl92d_phy_enable_anotherphy()` checks whether the peer MAC is powered. If it is off, the function enables BB/RF power through DBI writes and returns that the caller should later power it down. `rtl92d_phy_powerdown_anotherphy()` performs the inverse check and writes a zero to the peer path LSSI parameter register when the peer MAC remains off.

`rtl92d_phy_rf6052_config()` chooses one or two RF paths based on RF type and MAC/PHY mode. In dual-MAC/dual-PHY mode it may first enable the other PHY and use DBI routing so MAC0 can load radio B or MAC1 can load radio A. For each active path it saves RF environment state, enables RF environment access, configures 3-wire RF address/data lengths, calls `rtl92d_phy_config_rf_with_headerfile()` with either radio A or radio B content, and restores the RF environment.

## Dependencies
This file includes local `phy.h`, `rf.h`, `dm.h`, and `hw.h` plus shared RTL8192D register, definition, and PHY-common headers. It depends on DBI helpers, BB register helpers, and the RF table loader in `phy.c`.

## Integration Points
`phy.c` calls `rtl92d_phy_rf6052_config()` from `rtl92d_phy_rf_config()`. The companion-PHY helpers are also used by `phy.c` during band switching, RF parameter reload, LCK reload, and BB/RF reconfiguration when one MAC must touch the other PHY's RF path.

## Risks
The most important risk is incorrect peer-PHY routing in dual-MAC mode: wrong DBI direction or stale `during_*` flags can write radio settings to the wrong path. The function mutates `rfpath` and `num_total_rfpath` during dual-MAC setup, so path-loop changes are hazardous. Failure handling jumps out without always undoing every intermediate state except the explicit post-loop powerdown paths.

## Test and Build Signals
Build success confirms RF table loader and DBI helper symbols resolve. Runtime signals include successful RF initialization on single-PHY and dual-PHY devices, correct 2.4 GHz/5 GHz operation per MAC, no `Radio[%d] Fail!!` trace, and clean suspend/resume or reinitialization after a peer PHY was temporarily enabled.

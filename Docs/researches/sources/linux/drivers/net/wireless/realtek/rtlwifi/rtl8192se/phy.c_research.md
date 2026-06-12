# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/phy.c

## Purpose
This file implements RTL8192SE PHY, baseband, RF, channel, bandwidth, TX power, RF power-state, firmware command IO, and EPHY parameter programming. It is the main bridge between driver policy and low-level BB/RF register operations.

## Important APIs and Data Structures
- `rtl92s_phy_query_bb_reg()` and `rtl92s_phy_set_bb_reg()` read/write baseband registers with bitmask handling.
- `rtl92s_phy_query_rf_reg()` and `rtl92s_phy_set_rf_reg()` serialize RF 3-wire access under `rf_lock`.
- `rtl92s_phy_set_bw_mode()` programs 20/40 MHz BB/MAC/RF bandwidth state.
- `rtl92s_phy_sw_chnl()` builds staged channel-switch command arrays and writes RF channel values plus TX power.
- `rtl92s_phy_set_rf_power_state()` transitions ERFON, ERFOFF, and ERFSLEEP, coordinating PCI queues, NIC power, LED state, and RF sleep.
- `rtl92s_phy_mac_config()`, `rtl92s_phy_bb_config()`, `rtl92s_phy_rf_config()`, and `rtl92s_phy_config_rf()` apply MAC/BB/AGC/RF tables from table data.
- `rtl92s_phy_set_fw_cmd()` maps driver firmware commands to command-map registers or legacy `WFM5` post-processing.

## Control Flow
Hardware init calls MAC, BB, and RF config functions, then reads original gain values and sets TX power. Runtime channel changes guard against concurrent bandwidth/channel work, execute staged pre/RF/post commands, and delay as needed. RF power changes handle wake, halt, and sleep paths with queue-drain waits. Firmware command flow first tries modern command-map programming based on firmware version and falls back to `_rtl92s_phy_set_fwcmd_io()` for legacy or post-processing commands.

## Dependencies
The file depends on local `reg.h`, `def.h`, `phy.h`, `rf.h`, `dm.h`, `fw.h`, `hw.h`, and `table.h`. It uses rtlwifi PCI, power-save, core, and register helpers. RF6052 helper functions are declared outside this listed subset but are direct build dependencies.

## Integration Points
`hw.c` calls PHY configuration, TX power, RF power-state, EPHY, and beacon firmware helpers. `dm.c` calls TX power and firmware command helpers. `fw.c` sets firmware version data consumed here. The complete HAL exposes the PHY query/set, channel, bandwidth, scan backup, and RF power callbacks.

## Risks
BB/RF register sequencing is timing-sensitive and uses fixed `udelay`/`mdelay` calls. RF access depends on correct `rf_pathmap`; invalid path mapping can skip writes or produce mismatched RF type warnings. Channel switching only supports channels 1-14 in this flow. Firmware command handling is highly version-dependent and has both command-map and `WFM5` paths, making regressions easy when firmware assumptions change. RF sleep waits for TX queues with a bounded loop; busy queues can force sleep after warnings.

## Test and Build Signals
Build signals include all table symbols and RF6052 helper references resolving. Runtime signals include successful BB/RF config, correct RF path count for RF type, valid channel switches, correct 20/40 MHz operation, TX power changes from EFUSE values, firmware command acceptance, RF sleep/wake stability, and beacon interval programming.

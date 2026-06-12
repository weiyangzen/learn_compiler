# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.c

## Purpose
This file implements RTL8192CU PHY and RF-register access, MAC/BB/RF table programming, bandwidth switching, baseband enablement, LC calibration, and RF power-state transitions.

## Important APIs/Data Structures
Public APIs include `rtl92cu_phy_query_rf_reg`, `rtl92cu_phy_set_rf_reg`, `rtl92cu_phy_mac_config`, `rtl92cu_phy_bb_config`, `_rtl92cu_phy_config_mac_with_headerfile`, `_rtl92cu_phy_config_bb_with_headerfile`, `_rtl92cu_phy_config_bb_with_pgheaderfile`, `rtl92cu_phy_config_rf_with_headerfile`, `rtl92cu_phy_set_bw_mode_callback`, `rtl92cu_bb_block_on`, `_rtl92cu_phy_lc_calibrate`, and `rtl92cu_phy_set_rf_power_state`.

## Control Flow
RF read/write chooses software 3-wire or firmware serial access, optionally read-modify-writing masked fields. MAC/BB/RF config walks hardware parameter tables selected in `hw.c`, writing register/value pairs and storing power-index offsets. Bandwidth callback updates MAC bandwidth registers, BB sideband/modulation registers, then RF bandwidth. RF power transitions resume or halt NIC power, wait for TX queues to drain, update LEDs, and set the cached RF state.

## Dependencies
The file depends on rtlwifi core, PCI/power/core helpers, CU register/definition/DM/RF/table headers, and shared RTL8192C PHY/DM/firmware helpers. Some RF power-state logic references PCI ring structures even though this is the CU directory, reflecting shared RTL8192C lineage.

## Integration Points
`hw.c` calls PHY config and calibration during hardware initialization. `sw.c` registers RF register access, BB table config, LC calibration, bandwidth callback, and RF power-state callbacks. `rf.c` supplies RF6052-specific bandwidth and power programming called here.

## Risks
Register table walking assumes correct lengths and pair/triple formats. RF power-state queue draining relies on ring state and can delay transitions. Bandwidth changes must keep MAC, BB, and RF fields synchronized or throughput and channel behavior degrade.

## Test/Build Signals
Signals include successful MAC/BB/RF table programming, channel-width changes between HT20 and HT40, LC calibration completion, RF on/off/IPS transitions, and no stuck queue warnings during sleep/off transitions.

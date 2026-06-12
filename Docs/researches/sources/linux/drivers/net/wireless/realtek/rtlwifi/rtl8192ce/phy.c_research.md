# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.c

## Purpose
This file provides RTL8192CE-specific PHY glue around the shared RTL8192C PHY code. It implements RF register locking wrappers, MAC/BB/RF table loading from `table.c`, bandwidth programming, LC calibration, and RF power-state transitions for the PCI device.

## Important APIs/Data Structures
Public APIs include `rtl92c_phy_query_rf_reg`, `rtl92c_phy_mac_config`, `rtl92c_phy_bb_config`, `rtl92ce_phy_set_rf_reg`, `_rtl92ce_phy_config_bb_with_headerfile`, `_rtl92ce_phy_config_bb_with_pgheaderfile`, `rtl92c_phy_config_rf_with_headerfile`, `rtl92ce_phy_set_bw_mode_callback`, `_rtl92ce_phy_lc_calibrate`, and `rtl92c_phy_set_rf_power_state`.

The file uses `struct rtl_priv`, `struct rtl_hal`, `struct rtl_phy`, `struct rtl_mac`, `struct rtl_ps_ctl`, `struct rtl_pci_priv`, and `struct rtl8192_tx_ring`. Configuration data comes from `RTL8192CE*` arrays declared in `table.h`.

## Control Flow
RF query/set operations take `rtlpriv->locks.rf_lock`, select software or firmware RF serial access according to `rtlphy->rf_mode`, apply masks, and call shared serial helpers. MAC config writes the MAC table and applies a 92C/88C-specific register adjustment. BB config enables BB/RF power blocks, initializes BB/RF register definitions, and runs the shared parafile setup.

Headerfile loaders choose 1T or 2T PHY/AGC/RF arrays based on chip version, then write address/value pairs to BB or RF registers with required delays. The power-index page loader stores per-rate offsets rather than directly writing them.

Bandwidth callback updates MAC `REG_BWOPMODE`/`REG_RRSR`, BB RF mode registers, CCK/OFDM sideband registers, RF6052 bandwidth, and clears `set_bwmode_inprogress`. LC calibration pauses TX or masks active TX, sets RF LC calibration bits, waits, then restores RF/MAC state. RF power-state handling enables NIC from IPS, turns RF on, turns RF off through IPS/card-level paths, or enters RF sleep after waiting for non-beacon TX queues to drain.

## Dependencies
The file depends on register definitions from `reg.h`, version/RF constants from `def.h`, table arrays from `table.c`, shared PHY helpers from `../rtl8192c/phy_common.h`, DM and firmware common headers, PCI TX ring definitions, and power-save helpers from parent rtlwifi code.

## Integration Points
`sw.c` registers these functions in `rtl_hal_ops` for RF register access, BB table loading, LC calibration, bandwidth callback, and RF power state. `hw.c` calls MAC/BB/RF config during init and relies on RF power transitions during card disable and power management. `rf.c` is called from the bandwidth callback to update RF6052 channel-width bits.

## Risks
The RF lock protects serial RF access, so bypassing these wrappers can race register programming. Table selection depends on accurate `rtlhal->version`; wrong chip detection leads to wrong RF/AGC programming. RF sleep waits for TX queues with a bounded loop, so busy queues can force a sleep attempt after warnings. Firmware RF serial paths are deprecated stubs in common code, so `RF_OP_BY_FW` would be risky here.

## Test/Build Signals
Build signals include successful compilation with `table.o`, `rf.o`, and common PHY exports. Runtime signals include successful MAC/BB/RF table application, correct 20/40 MHz operation, no RF register timeout warnings, working IPS/LPS transitions, and successful LC calibration on both 1T and 2T devices.

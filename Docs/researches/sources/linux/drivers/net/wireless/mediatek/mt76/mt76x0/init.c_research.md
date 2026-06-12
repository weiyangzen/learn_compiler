# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/init.c

## Purpose
This file implements common MT76x0 hardware bring-up, reset, MAC/BBP register initialization, MAC stop, and device registration support shared by USB and PCIe variants.

## Important APIs/data structures
Exported functions are `mt76x0_chip_onoff()`, `mt76x0_mac_stop()`, `mt76x0_init_hardware()`, and `mt76x0_register_device()`. Internal helpers include `mt76x0_set_wlan_state()`, `mt76x0_reset_csr_bbp()`, `mt76x0_init_bbp()`, `mt76x0_init_mac_registers()`, and `mt76x0_init_txpower()`. Register tables come from `initvals.h` and `initvals_init.h`.

## Control flow
`mt76x0_chip_onoff()` reads `MT_WLAN_FUN_CTRL`, optionally asserts WLAN/RF reset bits, then delegates to `mt76x0_set_wlan_state()` to enable or disable WLAN and poll PLL/XTAL readiness. `mt76x0_init_hardware()` waits for WPDMA and MAC readiness, resets CSR/BBP, selects MCU queue behavior, writes MAC tables, waits for TX/RX idle, initializes BBP tables, saves the RX filter, clears shared keys and WCIDs, initializes EEPROM, and initializes the PHY.

`mt76x0_mac_stop()` disables ED CCA, waits for TX page counters and MAC TX idle, disables RX/TX, waits for RX queues to drain, and warns if TX or RX does not stop. `mt76x0_register_device()` initializes mt76x02 common state, configures MAC address lists, registers the mt76 device, adjusts 5 GHz VHT LDPC capability, computes per-channel initial power, and initializes debugfs.

## Dependencies
The file depends on `mt76x0.h`, `eeprom.h`, `mcu.h`, register init tables, and shared mt76x02 helpers for DMA/MAC readiness, MCU function selection, key/WCID setup, device registration, debugfs, and rate tables.

## Integration points
PCIe probe calls into `mt76x0_init_hardware()` after firmware and DMA initialization and then `mt76x0_register_device()`. USB code outside this work item likely uses the same common functions. The PHY and EEPROM modules are staged from this file: EEPROM must be parsed before `mt76x0_phy_init()`, and txpower is initialized after mt76 device registration creates supported bands.

## Risks
The bring-up order is hardware-sensitive. Moving EEPROM init before BBP/MAC readiness, or PHY init before calibration data is loaded, can break devices. `mt76x0_mac_stop()` uses raw page-counter registers and polling loops; changes can leave DMA or MAC active during reset/suspend. The WLAN clock is intentionally not disabled because it affects probe responsiveness, so power-management changes must preserve that behavior.

## Test/build signals
Runtime signals include successful probe with no PLL/XTAL, WPDMA, MAC, or BBP readiness errors. Stop/remove/suspend should not log MAC TX/RX stop warnings. Registration should expose 2 GHz/5 GHz bands according to EEPROM capabilities and should populate channel max-power values.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.c

## Purpose
`hw.c` is the main RTL8723AE PCI hardware-control implementation. It translates rtlwifi/mac80211 operations into register programming for MAC initialization, firmware download sequencing, beacon/media state, interrupts, EEPROM/EFUSE decoding, rate adaptation, GPIO radio state, security CAM keys, Bluetooth coexistence bootstrap, and adapter power-down.

## Important APIs and Data Structures
- `rtl8723e_hw_init()` is the central hardware bring-up path used by the HAL ops table in `sw.c`.
- `rtl8723e_get_hw_reg()` and `rtl8723e_set_hw_reg()` implement the generic `HW_VAR_*` dispatch interface used by rtlwifi core code.
- Media and beacon APIs include `rtl8723e_set_network_type()`, `rtl8723e_set_check_bssid()`, `rtl8723e_set_qos()`, `rtl8723e_set_beacon_related_registers()`, and `rtl8723e_set_beacon_interval()`.
- Power and interrupt APIs include `rtl8723e_card_disable()`, `rtl8723e_enable_interrupt()`, `rtl8723e_disable_interrupt()`, `rtl8723e_interrupt_recognized()`, and `rtl8723e_update_interrupt_mask()`.
- EEPROM/EFUSE paths populate `struct rtl_efuse`, `struct rtl_hal`, `struct rtl_phy`, and `rtlpriv->btcoexist`.
- Security setup uses `rtl8723e_enable_hw_security_config()` and `rtl8723e_set_key()` to program rtlwifi CAM entries.

## Control Flow
Initialization starts in `rtl8723e_hw_init()`: it marks adapter init active, temporarily enables local IRQs, disables ASPM, initializes MAC through `_rtl8712e_init_mac()`, downloads firmware, applies MAC/BB/RF configuration, enables RF paths and baseband blocks, writes security config, sets MAC address, enables ASPM, initializes Bluetooth coexistence hardware, runs IQK/LC calibration, applies EFUSE PA-bias tweaks, and starts dynamic management.

`_rtl8712e_init_mac()` performs the NIC-enable power sequence, ePHY setup, LLT table initialization when MAC was not already enabled, interrupt/status clearing, FIFO and DMA ring base programming, receive/transmit config installation, and LED state refresh. `_rtl8723e_llt_table_init()` programs the linked-list transmit packet buffer pages with polling via `_rtl8723e_llt_write()`.

Runtime operations flow through the `HW_VAR_*` switch in `rtl8723e_set_hw_reg()`: address/BSSID/basic-rate/SIFS/slot/AMPDU/ACM/RCR/retry/EFUSE/power-mode/AID/TSF/FW-LPS/P2P cases write registers and sometimes send H2C firmware commands. Media changes pass through `_rtl8723e_set_media_status()`, which selects MSR mode, gates beacon transmission, updates beacon subfunctions, and drives LED state.

EEPROM flow starts in `rtl8723e_read_eeprom_info()`: it selects Wi-Fi EFUSE, reads chip version, detects EEPROM vs EFUSE and autoload status, calls `_rtl8723e_read_adapter_info()`, reads transmit-power tables with `_rtl8723e_read_txpower_info_from_hwpg()`, reads BT coexistence info, derives OEM ID, and applies LED customization.

Shutdown uses `rtl8723e_card_disable()` to force no-link media state, optionally power off LED, mark halt power-save level, run `_rtl8723e_poweroff_adapter()`, and invalidate IQK state. `_rtl8723e_poweroff_adapter()` runs LPS enter and NIC disable power sequences, resets firmware/MCU state, and locks power-control registers.

## Dependencies
- Uses rtlwifi core types and helpers from `../wifi.h`, `../base.h`, `../efuse.h`, `../cam.h`, `../ps.h`, `../pci.h`, and `../regd.h`.
- Uses local register definitions from `reg.h`, local PHY/RF entry points from `phy.h`, firmware APIs from `fw.h` and `../rtl8723com/fw_common.h`, LED APIs from `led.h`, power sequences from `pwrseq.h`, and BT constants from `btc.h`.
- Calls shared RTL8723 common PHY/DM helpers such as `rtl8723_phy_*`, `rtl8723e_dm_*`, and firmware H2C routines.

## Integration Points
- `sw.c` wires these functions into `struct rtl_hal_ops`, making them the active PCI driver's hardware backend.
- `phy.c` and `rf.c` provide the RF/BB operations called during init, channel changes, TX power changes, and RF power-state transitions.
- `pwrseq.c` exports arrays consumed by `rtl_hal_pwrseqcmdparsing()` in MAC init and poweroff.
- `trx.c` relies on hardware configuration and rate-mask state established here; rate updates call firmware H2C commands.
- mac80211 state enters through rtlwifi core callbacks, then lands here via HAL ops for association, key setup, beacon timing, and power state.

## Risks
- Many register values are magic constants; incorrect edits can break hardware init, DMA rings, firmware power state, or regulatory TX power.
- `rtl8723e_set_hw_reg()` casts `u8 *val` to several incompatible pointer types, so callers must pass exactly matching storage.
- Power sequencing and RF power transitions mix firmware, register, and lock state; ordering changes can hang hardware or leave interrupts enabled at the wrong time.
- EEPROM autoload failure falls back to defaults; changes to default parsing may violate TX power or BT coexistence assumptions.
- CAM key indexing differs across WEP, group, pairwise, AP, and ad-hoc paths; off-by-one or stale key-buffer assumptions can break encryption.

## Test and Build Signals
- Build coverage should include the `rtl8723ae` module with `hw.c`, `phy.c`, `rf.c`, `pwrseq.c`, `trx.c`, and `sw.c` together.
- Runtime smoke signals are successful firmware load, MAC/BB/RF init without `Init MAC failed`, valid EFUSE logs, IRQ recognition, association, beacon operation in AP/IBSS, and suspend/card-disable recovery.
- Security paths need WPA/WEP/CCMP connection checks with hardware crypto enabled and disabled.
- Power paths need IPS/LPS, hardware radio switch, unload/reload, and BT-coexistence enabled-device checks.

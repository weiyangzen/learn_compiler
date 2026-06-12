# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.c

## Purpose
`hw.c` is the RTL8188EE hardware-control core. It performs MAC/PCIe bring-up, power sequencing, firmware download handoff, interrupt masking, beacon/TSF programming, hardware variable get/set dispatch, EFUSE/EEPROM parsing, rate-table/mask updates, security CAM programming, Bluetooth coexistence setup, RF-kill handling, and card disable/poweroff.

## Important APIs and Data Structures
- Primary exported operations: `rtl88ee_hw_init()`, `rtl88ee_card_disable()`, `rtl88ee_get_hw_reg()`, `rtl88ee_set_hw_reg()`, `rtl88ee_read_eeprom_info()`, interrupt enable/disable/recognize functions, beacon/QoS/network-type setters, rate-table updater, RF GPIO check, security setup, key setup, BT coexistence init, suspend/resume stubs, and `rtl88ee_fw_clk_off_timer_callback()`.
- Uses shared rtlwifi state objects: `struct rtl_priv`, `struct rtl_hal`, `struct rtl_mac`, `struct rtl_phy`, `struct rtl_ps_ctl`, `struct rtl_pci`, `struct rtl_efuse`, and `struct rtl_bt_coexist`.
- Static helpers manage beacon control, firmware LPS clock on/off, LLT table programming, MAC initialization, ASPM back-door setup, chip-version detection, media status, EFUSE power parsing, and adapter-info parsing.
- Security key programming uses CAM helpers and maps software encryption IDs to hardware CAM algorithm IDs.

## Control Flow
- `rtl88ee_hw_init()` disables ASPM, checks whether MAC is already enabled, executes `_rtl88ee_init_mac()`, downloads firmware, initializes firmware state, configures MAC/BB/RF through `phy.c`, resets CAM, enables hardware security, sets the MAC address, re-enables ASPM, performs RF path switch and IQK/LCK/TX power tracking, applies PA-bias/voltage EFUSE tweaks, and initializes DM.
- `_rtl88ee_init_mac()` runs the NIC enable power-sequence flow, initializes LLT/page boundaries when needed, writes DMA descriptor base addresses, clears interrupts, configures RX/TX control, and refreshes LED state.
- `rtl88ee_set_hw_reg()` is a central dispatcher for MAC address, BSSID, rate, SIFS/slot/QoS, security, RCR, retry limits, EFUSE accounting, firmware RPWM/power-mode/join/P2P commands, AID, TSF correction, and keep-alive.
- `rtl88ee_read_eeprom_info()` detects chip version, EEPROM/EFUSE boot mode, autoload status, adapter info, RF path enablement, and OEM LED behavior.
- `rtl88ee_card_disable()` clears link state, updates media/LED state, marks HALT_NIC power level, powers the adapter down through power-sequence flows, and invalidates IQK state.

## Dependencies
- Includes rtlwifi core headers for EFUSE, regulatory, CAM, power save, PCI, and power-sequence command parsing, plus rtl8188ee `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, `led.h`, `hw.h`, and `pwrseq.h`.
- Calls firmware functions in `fw.c`, PHY functions in `phy.c`, DM init in `dm.c`, LED functions in `led.c`, and power-sequence arrays from `pwrseq.c`.
- Uses mac80211 station/channel/interface state and Linux DMA/sk_buff/spinlock APIs.

## Integration Points
- The driver ops table in the wider rtl8188ee module points into these exported functions for hardware lifecycle and configuration.
- `phy.c` is invoked for MAC/BB/RF table application, channel access changes, IO commands, RF path switching, and calibrations.
- `fw.c` receives power-mode, join, reserved-page, rate-mask, keep-alive, and P2P commands routed from `rtl88ee_set_hw_reg()`.
- `dm.c` depends on EFUSE antenna and TX power data parsed here before dynamic management starts.
- `pwrseq.c/h` provide the NIC enable/disable/LPS flows interpreted by shared rtlwifi power-sequence code.

## Risks
- Initialization has many hardware side effects and returns `1` for several failures rather than standard negative errno values.
- Firmware download errors may be obscured because `rtl88e_download_fw()` currently returns success even after logging readiness failure.
- Several EFUSE parsing fallbacks silently use defaults; incorrect defaults can affect regulatory, TX power, antenna diversity, or BT coexistence behavior.
- `rtl88ee_set_hw_reg()` casts `u8 *` to wider types; callers must pass correctly aligned and sized storage.
- Empty suspend/resume stubs mean system power-management behavior depends on external rtlwifi layers or is incomplete for this hardware slice.

## Test/Build Signals
- Build coverage should include PCI DMA descriptor setup, CAM helpers, EFUSE helpers, and mac80211 station fields used for rate masks.
- Runtime debug categories include `COMP_INIT`, `COMP_POWER`, `COMP_SEC`, `COMP_INTR`, `COMP_BEACON`, `COMP_RATR`, and `COMP_RF`.
- Hardware validation should cover cold init, warm init, firmware failure handling, card disable/re-enable, interrupt recognition, association/disassociation, AP/adhoc beaconing, key add/delete/clear-all, RF kill, and BT coexistence EFUSE variants.

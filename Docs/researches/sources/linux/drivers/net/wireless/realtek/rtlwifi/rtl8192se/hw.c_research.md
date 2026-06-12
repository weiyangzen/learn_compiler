# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/hw.c

## Purpose
This file implements RTL8192SE hardware lifecycle and MAC-facing operations: hardware initialization, register get/set dispatch, security configuration, interrupts, beacon and QoS setup, EFUSE/EEPROM parsing, rate table updates, RF-kill checking, key programming, suspend, and resume.

## Important APIs and Data Structures
- `rtl92se_hw_init()` performs the main bring-up sequence: disables ASPM, prepares MAC before firmware download, downloads firmware, configures MAC/BB/RF, sets TX power, programs MAC address, initializes RA/security/EDCA/MRC/LED/DM, and restores IRQ flags.
- `rtl92se_get_hw_reg()` and `rtl92se_set_hw_reg()` are generic HAL variable dispatchers for RCR, RF state, TSF, BSSID, basic rate, slot/SIFS, AMPDU parameters, ACM, MRC, and firmware LPS state.
- `rtl92se_read_eeprom_info()` and `_rtl92se_read_adapter_info()` parse EFUSE data into MAC address, power tables, regulatory fields, thermal meter, crystal cap, RF type, and channel plan.
- `rtl92se_update_hal_rate_tbl()` selects either rate-table or rate-mask update logic based on DM state.
- `rtl92se_set_key()` programs or clears CAM entries for WEP/TKIP/AES pairwise and group keys.

## Control Flow
The core flow is hardware initialization, which sequences power/MAC preparation, firmware load, MAC/PHY/RF table programming, TX power derivation, firmware RA setup, ASPM-related EPHY changes, security initialization, LED power-on, and DM init. Runtime control enters through HAL ops for network type, QoS, interrupts, beacon interval, rate updates, RF-kill polling, and key changes. Card disable reverses parts of the flow by setting no-link media state, halting RF, refreshing GPIO/LED state, and enabling ASPM.

## Dependencies
The file depends on local `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, `led.h`, and `hw.h`. It also uses rtlwifi shared EFUSE, CAM, power-save, PCI, regulatory, and base helpers. Firmware and PHY functions are central dependencies for init success.

## Integration Points
The complete RTL8192SE software registration publishes this file's functions as HAL callbacks. `fw.c` supplies firmware download and H2C helpers; `phy.c` supplies MAC/BB/RF configuration, TX power, firmware command IO, beacon firmware programming, and EPHY changes; `dm.c` supplies dynamic-management initialization; `led.c` supplies LED state changes.

## Risks
Initialization is long and hardware-order dependent. A failure after IRQs are locally enabled must still restore flags and clear `being_init_adapter`. EFUSE parsing assumes valid offsets and sets many RF/power fields only when autoload succeeds. Several `set_hw_reg` cases are stubs, so common code may believe a variable was handled when no register was touched. RF-kill checking temporarily powers domains and must re-halt hardware to avoid excess current. Rate update code has many mode/RSSI/RF-type masks, so compatibility bugs can appear as poor throughput rather than obvious failures.

## Test and Build Signals
Build signals include all HAL callback prototypes resolving and no missing register constants. Runtime signals include successful firmware download, MAC/BB/RF config logs, valid EFUSE autoload, interrupts firing and clearing, beacon interval programming, CAM key install/delete behavior, RF-kill state changes, and functional association plus traffic across B/G/N modes.

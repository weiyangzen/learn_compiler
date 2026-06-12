# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.c

## Purpose
`hw.c` is the RTL8723BE hardware-control core. It handles MAC/power bring-up, firmware download sequencing, descriptor ring address programming, beacon control, firmware LPS state, interrupt masks, EEPROM/EFUSE parsing, media/QoS setup, rate-mask H2C updates, RF-kill GPIO checks, CAM key programming, BT coexistence initialization, and card shutdown.

## Important APIs/data structures
- Public hardware ops include `rtl8723be_hw_init`, `rtl8723be_card_disable`, `rtl8723be_get_hw_reg`, `rtl8723be_set_hw_reg`, interrupt enable/disable/recognition, network type, BSSID filtering, QoS, beacon registers, rate table updates, channel access, GPIO radio checking, hardware security, CAM key setup, EEPROM reading, BT coexistence info/init, suspend, and resume.
- Private helpers cover beacon queue cleanup, beacon control bit mutation, firmware clock-on/off and FWLPS enter/leave, reserved-page download, LLT table setup, MAC init, PCIe DBI/MDIO access, ASPM back-door tuning, adapter power-off, PCIe DMA hang reset, chip-version reading, adapter-info parsing, and TX power EFUSE parsing.
- Core state is held in `rtlpriv`, `rtlhal`, `rtlpci`, `rtlphy`, `rtlefuse`, `ppsc`, `mac`, and `btcoexist` substructures.

## Control flow
`rtl8723be_hw_init` enables local interrupts during init, disables ASPM, detects existing MAC state, resets PCIe DMA if hung, powers off stale MAC state, runs MAC power-on and LLT setup, downloads firmware, configures MAC/BB/RF, restores RCR bits, initializes descriptor DMA addresses and hardware registers, enables security, sets the MAC address, tunes ASPM, initializes BT coexistence, performs RF path selection and calibration, releases RX and PCIe DMA, then initializes dynamic management.

`rtl8723be_set_hw_reg` is the central dispatcher for mac80211/rtlwifi hardware variables. It writes MAC addresses, BSSID, basic rates, SIFS/slot/QoS/AMPDU parameters, RCR, retry limits, RPWM, firmware power mode, FWLPS actions, join-BSS reports, AID, TSF, P2P offload, and keep-alive commands.

Shutdown sets media no-link, updates LEDs, marks halt-NIC power level, and runs the power-off sequence. EEPROM reading derives chip version, RF path availability, EFUSE/EEPROM boot type, board/package/OEM identity, TX power tables, channel plan, and BT coexistence fields.

## Dependencies
The file depends on rtlwifi common headers (`wifi.h`, `efuse.h`, `base.h`, `regd.h`, `cam.h`, `ps.h`, `pci.h`), local RTL8723BE headers (`reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, `led.h`, `hw.h`, `pwrseq.h`), shared RTL8723 common PHY/DM/FW helpers, power-sequence parsing, BT coexistence ops, Linux kernel helpers, DMA APIs, skbuff queues, spinlocks, timers, and mac80211 station/interface state.

## Integration points
This file is the main implementation behind the driver ops declared in `hw.h` and registered elsewhere in the rtl8723be driver. It calls `fw.c` for H2C messages and reserved pages, `phy.c` for MAC/BB/RF configuration, channel/RF power/calibration, `dm.c` for dynamic management init and TX power tracking, `led.c` for LED state, `pwrseq.c` arrays through `pwrseq.h`, `cam` helpers for security, and BT coexistence callbacks when present.

## Risks
The init path is sensitive to register ordering, firmware readiness, PCIe DMA hang recovery, and power-sequence success. Many `set_hw_reg` cases cast `u8 *val` to larger types, so callers must pass correctly aligned/lifetime-safe data. EEPROM parsing has extensive OEM ID lists and default handling; incorrect fallback can misconfigure power, channels, LEDs, or BT coexistence. PCIe/ASPM back-door writes touch configuration space and ePHY registers, so platform compatibility is a central risk.

## Test/build signals
Build signals include successful linking against firmware, PHY, DM, CAM, pwrseq, and BT coexistence helpers. Runtime signals include successful firmware download, correct descriptor DMA setup, no PCIe DMA hang after init, interrupts firing and clearing, association transitions updating media/beacon state, correct EEPROM-derived MAC/channel/power values, CAM encryption working, RF-kill GPIO reporting, and clean card disable without TX/RX queue leaks.

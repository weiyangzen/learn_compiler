# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.h

## Purpose

`hw.h` declares the RTL8821AE/RTL8812AE hardware-control interface implemented by `hw.c`. It exposes the functions that other rtlwifi driver layers use for adapter initialization, register-variable access, interrupt control, network mode changes, beacon setup, rate adaptation, RF-kill checks, hardware security, Bluetooth coexistence, suspend/resume hooks, promiscuous receive filtering, and WoWLAN pattern programming.

## Important APIs/Data Structures

- Hardware lifecycle: `rtl8821ae_hw_init()`, `rtl8821ae_card_disable()`, `rtl8821ae_suspend()`, and `rtl8821ae_resume()`.
- Register and configuration access: `rtl8821ae_get_hw_reg()` and `rtl8821ae_set_hw_reg()` use `variable` IDs and byte-buffer payloads shared with the rtlwifi hardware ops abstraction.
- EEPROM/efuse: `rtl8821ae_read_eeprom_info()` starts chip-version and adapter-info discovery.
- Interrupts: `rtl8821ae_interrupt_recognized()`, `rtl8821ae_enable_interrupt()`, `rtl8821ae_disable_interrupt()`, and `rtl8821ae_update_interrupt_mask()` operate on `struct rtl_int` and PCI interrupt masks.
- Link/beacon/QoS: `rtl8821ae_set_network_type()`, `rtl8821ae_set_check_bssid()`, `rtl8821ae_set_qos()`, `rtl8821ae_set_beacon_related_registers()`, `rtl8821ae_set_beacon_interval()`, `_rtl8821ae_stop_tx_beacon()`, and `_rtl8821ae_resume_tx_beacon()`.
- Rate adaptation: `rtl8821ae_update_hal_rate_tbl()` consumes `struct ieee80211_sta`, RSSI level, and bandwidth update state.
- RF/security/power: `rtl8821ae_gpio_radio_on_off_checking()`, `rtl8821ae_enable_hw_security_config()`, and `rtl8821ae_set_key()`.
- BT/WoWLAN helpers: `rtl8821ae_bt_reg_init()`, `rtl8821ae_bt_hw_init()`, `rtl8821ae_allow_all_destaddr()`, and `rtl8821ae_add_wowlan_pattern()`.
- Data types referenced but defined elsewhere include `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `struct rtl_wow_pattern`, and enums such as `nl80211_iftype`.

## Control Flow

This header has no executable control flow. Its shape defines the callable surface into `hw.c`: startup code can call `rtl8821ae_read_eeprom_info()` followed by `rtl8821ae_hw_init()`, mac80211 state changes can call network/beacon/QoS/rate functions, interrupt code can call recognition and mask functions, key-management code can call security setup and CAM key programming, and suspend paths can call card disable plus WoWLAN helpers.

One notable design detail is that `_rtl8821ae_stop_tx_beacon()` and `_rtl8821ae_resume_tx_beacon()` are declared despite underscore-prefixed names, so they are intended to be visible outside `hw.c` within this driver component.

## Dependencies

- The header relies on prior inclusion of kernel and rtlwifi declarations for `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `struct rtl_wow_pattern`, `enum nl80211_iftype`, and fixed-width integer aliases.
- It is guarded by `__RTL8821AE_HW_H__`.
- Implementations are in `hw.c`; callers also depend on register, firmware, PHY, CAM, PCI, and mac80211 state definitions provided by surrounding rtlwifi headers.

## Integration Points

- This header is the integration contract for the RTL8821AE hardware ops used by the broader `rtlwifi` PCI driver.
- It connects hardware initialization and shutdown to PCI/mac80211 lifecycle code.
- It connects mac80211 link, beacon, QoS, station rate, and key events to RTL8821AE register and firmware programming.
- It exposes WoWLAN pattern setup and destination-address filtering for power-management and packet-filtering paths.
- It exposes BT coexistence initialization hooks that the wider Realtek coexistence subsystem can call during setup.

## Risks

- The generic `get_hw_reg`/`set_hw_reg` signatures use untyped `u8 *` buffers, so the header does not encode payload size or type. Misuse by callers can produce register corruption or bad state without compiler diagnostics.
- Several functions depend on side effects in shared `rtl_priv` state rather than explicit parameters, which makes call ordering important.
- The underscore-prefixed beacon helpers are externally declared; they look private by name but are part of the file-level contract.
- Empty suspend/resume implementations in `hw.c` still appear as public hooks here, so callers may assume functionality that is not present in this source subset.

## Test/Build Signals

- Compile checks should catch prototype drift between `hw.h` and `hw.c`.
- Integration tests should confirm the hardware ops table or call sites pass correctly typed payloads to `rtl8821ae_get_hw_reg()` and `rtl8821ae_set_hw_reg()`.
- Link/load testing should verify all declared symbols are defined exactly once by the RTL8821AE object files.
- Behavioral testing should focus on the call groups exposed here: init/disable, interrupts, network/beacon transitions, rate updates, RF-kill, key programming, and WoWLAN pattern handling.

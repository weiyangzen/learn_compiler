# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/hw.h

## Purpose
`hw.h` declares the RTL8192EE hardware operations implemented in `hw.c`. It is the public contract used by the chip's software glue and shared rtlwifi layers for initialization, power control, interrupt handling, register-variable dispatch, beacon configuration, security, rate control, EFUSE parsing, Bluetooth coexistence, and suspend/resume hooks.

## Important APIs/Data Structures
- Hardware lifecycle: `rtl92ee_hw_init()`, `rtl92ee_card_disable()`, `rtl92ee_suspend()`, and `rtl92ee_resume()`.
- Register-variable API: `rtl92ee_get_hw_reg()` and `rtl92ee_set_hw_reg()`.
- Interrupt API: `rtl92ee_interrupt_recognized()`, `rtl92ee_enable_interrupt()`, `rtl92ee_disable_interrupt()`, and `rtl92ee_update_interrupt_mask()`.
- MAC/beacon/rate/security APIs: `rtl92ee_set_network_type()`, `rtl92ee_set_check_bssid()`, `rtl92ee_set_qos()`, beacon interval helpers, `rtl92ee_update_hal_rate_tbl()`, `rtl92ee_update_channel_access_setting()`, `rtl92ee_enable_hw_security_config()`, and `rtl92ee_set_key()`.
- Board/coexistence APIs: `rtl92ee_read_eeprom_info()`, `rtl92ee_read_bt_coexist_info_from_hwpg()`, `rtl92ee_bt_reg_init()`, and `rtl92ee_bt_hw_init()`.

## Control Flow
This header has no executable flow, but it defines the call surface for the hardware state machine. Probe/start paths call EEPROM parsing and `rtl92ee_hw_init()`, runtime paths call register-variable and beacon/rate/security helpers, interrupt service paths call the interrupt helpers, and stop paths call `rtl92ee_card_disable()`.

## Dependencies
- Requires the surrounding rtlwifi type universe to provide `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `enum nl80211_iftype`, and fixed-width integer types.
- The prototypes depend on hardware-variable enums, security algorithm values, and LED/power-mode state defined outside this header.

## Integration Points
- Included by `hw.c` for self-consistency and by the RTL8192EE driver registration code that wires these functions into rtlwifi operation tables.
- Bridges mac80211-facing actions such as association, key install, QoS, channel access, and monitor/promiscuous behavior into chip-specific register programming.
- Exposes `rtl92ee_fw_clk_off_timer_callback()` for timer work tied to firmware low-power state.

## Risks
- The `u8 *val` register-variable interface is intentionally generic and not type-safe; callers must match each `HW_VAR_*` selector to the exact expected pointed-to type.
- Several declarations expose low-level operations directly, so misuse can bypass ordering guarantees enforced in `rtl92ee_hw_init()` and power-management paths.
- Empty suspend/resume implementations still appear in the public contract, which can hide missing platform power behavior.

## Test/Build Signals
- Header build health is checked by consumers compiling against all declared functions with matching definitions in `hw.c`.
- Signature drift is caught by C compilation because these functions are assigned to driver operation tables or called by sibling RTL8192EE files.

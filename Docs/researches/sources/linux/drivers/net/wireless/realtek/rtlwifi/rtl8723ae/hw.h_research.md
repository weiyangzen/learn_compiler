# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.h

## Purpose
`hw.h` declares the RTL8723AE hardware-control surface implemented by `hw.c` and consumed by `sw.c` and rtlwifi integration code. It is the local contract for register access dispatch, initialization, interrupts, media/beacon setup, rate updates, GPIO radio checks, security CAM programming, Bluetooth coexistence setup, and suspend/resume hooks.

## Important APIs and Data Structures
- `CHK_SVID_SMID()` is a convenience macro for matching EEPROM subvendor/subsystem IDs against `rtlefuse`.
- Initialization and teardown declarations: `rtl8723e_hw_init()`, `rtl8723e_card_disable()`, `rtl8723e_suspend()`, and `rtl8723e_resume()`.
- Register dispatch declarations: `rtl8723e_get_hw_reg()` and `rtl8723e_set_hw_reg()`.
- MAC operation declarations: network type, BSSID checking, QoS, beacon registers, beacon interval, interrupt masks, channel access, and rate table updates.
- Security and BT declarations: `rtl8723e_enable_hw_security_config()`, `rtl8723e_set_key()`, `rtl8723e_read_bt_coexist_info_from_hwpg()`, `rtl8723e_bt_reg_init()`, and `rtl8723e_bt_hw_init()`.

## Control Flow
This header has no executable control flow. Its prototypes define the callable entry points that `sw.c` assigns into `struct rtl_hal_ops`, and that other RTL8723AE files include when they need hardware services from `hw.c`.

## Dependencies
- Depends on kernel/mac80211 and rtlwifi types such as `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `enum nl80211_iftype`, and fixed-width integer types being visible through earlier includes in translation units.
- The `CHK_SVID_SMID()` macro assumes a local variable named `rtlefuse`, so it is context-sensitive.

## Integration Points
- `sw.c` includes this header to populate HAL callbacks.
- `hw.c` includes it to keep definitions aligned with declarations.
- Firmware, PHY, TRX, and rtlwifi core code reach these functions through the callback table rather than direct inclusion in most cases.

## Risks
- The context-sensitive macro can be misused in scopes without `rtlefuse`.
- The declarations expose untyped `u8 *val` register-dispatch APIs; compile-time checking cannot validate payload type or size.
- Adding/removing prototypes without updating `sw.c` callback wiring can leave dead code or missing HAL operations.

## Test and Build Signals
- Header validity is checked by compiling all RTL8723AE translation units that include it.
- Callback coverage can be confirmed by verifying `sw.c` initializes HAL ops for the declared runtime operations.

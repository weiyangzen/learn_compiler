# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.h

## Purpose
`hw.h` declares the exported RTL8188EE hardware operation surface implemented by `hw.c`. It is a compact interface for lifecycle control, register variable dispatch, interrupts, network/QoS/beacon settings, rate updates, RF GPIO checks, security CAM setup, Bluetooth coexistence setup, suspend/resume hooks, and the firmware clock-off timer callback.

## Important APIs and Data Structures
- Lifecycle APIs: `rtl88ee_hw_init()`, `rtl88ee_card_disable()`, `rtl88ee_suspend()`, and `rtl88ee_resume()`.
- Hardware variable APIs: `rtl88ee_get_hw_reg()` and `rtl88ee_set_hw_reg()`.
- Runtime configuration APIs: `rtl88ee_set_network_type()`, `rtl88ee_set_check_bssid()`, `rtl88ee_set_qos()`, beacon setters, interrupt functions, rate-table update, channel access update, and GPIO radio check.
- Security and coexistence APIs: `rtl88ee_enable_hw_security_config()`, `rtl88ee_set_key()`, `rtl8188ee_read_bt_coexist_info_from_hwpg()`, `rtl8188ee_bt_reg_init()`, and `rtl8188ee_bt_hw_init()`.

## Control Flow
- The header itself has no executable flow.
- The declared functions are used by the broader rtlwifi operation table and internal modules to enter `hw.c` lifecycle/configuration paths.

## Dependencies
- Requires declarations for `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `struct timer_list`, `enum nl80211_iftype`, and fixed-width integer/bool types from surrounding includes.
- The public key API expects encryption algorithm identifiers compatible with rtlwifi CAM code.

## Integration Points
- Included by `hw.c` and likely by the rtl8188ee ops registration file outside this work item.
- Bridges mac80211 events to hardware actions: network type, QoS, beacons, rate tables, key programming, and suspend/resume.
- Exposes BT coexistence parsing/init hooks used by adapter-info logic and setup code.

## Risks
- The header guard name still references RTL92CE, which is misleading for RTL8188EE maintenance.
- `rtl88ee_suspend()` and `rtl88ee_resume()` are declared even though the current implementation is empty, which can imply stronger PM support than exists here.
- `rtl88ee_set_hw_reg()`/`get_hw_reg()` use generic byte pointers, so type safety depends entirely on callers.

## Test/Build Signals
- Compile failures in ops registration or mac80211 callbacks will show if prototypes drift from implementation.
- Runtime validation is tied to the `hw.c` entry points; this header has no standalone test signal.

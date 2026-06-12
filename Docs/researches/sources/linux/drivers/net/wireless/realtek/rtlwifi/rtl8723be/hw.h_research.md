# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.h

## Purpose
This header declares the RTL8723BE hardware-control interface consumed by the rtlwifi core and other local driver modules.

## Important APIs/data structures
- Initialization and lifecycle APIs: `rtl8723be_hw_init`, `rtl8723be_card_disable`, `rtl8723be_suspend`, and `rtl8723be_resume`.
- Register access dispatch: `rtl8723be_get_hw_reg` and `rtl8723be_set_hw_reg`.
- Interrupt APIs: `rtl8723be_interrupt_recognized`, `rtl8723be_enable_interrupt`, `rtl8723be_disable_interrupt`, and `rtl8723be_update_interrupt_mask`.
- MAC/media APIs: `rtl8723be_set_network_type`, `rtl8723be_set_check_bssid`, `rtl8723be_set_qos`, beacon register setters, and channel-access updates.
- Security/rate/EEPROM/BT APIs: `rtl8723be_enable_hw_security_config`, `rtl8723be_set_key`, `rtl8723be_update_hal_rate_tbl`, `rtl8723be_read_eeprom_info`, `rtl8723be_read_bt_coexist_info_from_hwpg`, `rtl8723be_bt_reg_init`, and `rtl8723be_bt_hw_init`.

## Control flow
The header has no runtime control flow. It defines the callable surface implemented in `hw.c` and used by driver operation tables and sibling modules.

## Dependencies
It depends on declarations of `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `enum nl80211_iftype`, and standard integer/bool types from the including context.

## Integration points
The software registration layer binds many of these functions into rtlwifi/mac80211 hardware ops. `dm.c`, `phy.c`, `fw.c`, and LED/security code interact indirectly through `rtlpriv->cfg->ops` callbacks that resolve to these implementations.

## Risks
Prototype drift between this header and `hw.c` will cause build failures or incorrect operation table wiring. Since `set_hw_reg` and `get_hw_reg` use generic `u8 *` payloads, consumers need out-of-band knowledge of the expected type for each `HW_VAR`.

## Test/build signals
Successful driver compilation checks signature consistency. Runtime signals include hardware init completion, interrupt recognition, link-mode changes, key programming, EEPROM parsing, and BT coexistence init through the registered ops.

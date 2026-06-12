# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.c

## Purpose
This file is the RTL8723AE Bluetooth coexistence policy engine. It interprets Wi-Fi/BT state, builds `btdm_8723` coexistence configurations, programs firmware/software/hardware mechanisms, handles media status notifications, and processes firmware C2H BT information.

## Important APIs/Data Structures
- Public APIs include `rtl8723e_dm_bt_coexist_8723`, `rtl8723e_dm_bt_set_bt_dm`, `rtl8723e_dm_bt_fw_coex_all_off_8723a`, `rtl8723e_dm_bt_sw_coex_all_off_8723a`, `rtl8723e_dm_bt_hw_coex_all_off_8723a`, `rtl_8723e_c2h_command_handle`, `rtl_8723e_bt_wifi_media_status_notify`, and `rtl8723e_dm_bt_turn_off_bt_coexist_before_enter_lps`.
- File-global `hal_coex_8723` stores the last applied `struct btdm_8723` policy.
- Policy fields include TDMA, PTA table values, RF LPF shrink, AGC/backoff, DAC swing, WLAN_ACT timing, retry index, PS-TDMA bytes, BT power reduction, and aggregate rejection.

## Control Flow
Media-status notification sends H2C command `0x19` with connected state, channel, and bandwidth. The main coexistence flow updates Wi-Fi state, checks common two-antenna cases, selects a mechanism for BT profiles/activity when needed, compares new policy with the cached one, and applies only changed settings. Applying policy fans out into firmware H2C commands, RF/BB register writes, PTA table writes, TDMA/PS-TDMA setup, rate-adaptation penalties, and aggregate rejection. All-off functions reset firmware, software, and hardware coexistence mechanisms. C2H handling reads firmware event headers and updates BT information/state that feeds later policy decisions.

## Dependencies
The file depends on `hal_btc.h`, PCI, PHY, firmware, register and chip definitions, and shared PHY helpers from `../rtl8723com/phy_common.h`. It calls helper APIs from `hal_bt_coexist.c` and H2C delivery from `fw.c`.

## Integration Points
`dm.c` invokes the coexistence path from the watchdog after RF/power-save checks. Firmware command mailboxes from `fw.c` carry BT policy to firmware. Hardware register writes directly affect PTA, RF filtering, BB gain/backoff, and WLAN/BT timing. Power-save entry calls turn coexistence off before IPS.

## Risks
The policy is stateful and uses many magic register/H2C values; small changes can harm either Wi-Fi or Bluetooth. Cached-policy comparison suppresses redundant writes but can also hide missing state resets if external hardware state changed. C2H parsing must match firmware event format. Some logic is cut-specific, so chip-version helpers in `def.h` must be correct.

## Test/Build Signals
Build signals include successful linking of both coexistence C files and firmware APIs. Runtime signals include media-status H2C logs, C2H BT info parsing, coexistence state-change logs only when expected, restored all-off state before IPS, and acceptable Wi-Fi/Bluetooth performance under HID/A2DP/PAN/SCO scenarios.

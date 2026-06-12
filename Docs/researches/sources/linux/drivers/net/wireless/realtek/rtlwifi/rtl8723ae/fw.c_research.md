# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.c

## Purpose
This file implements RTL8723AE host-to-firmware command delivery and firmware-assisted power-save setup. It writes H2C mailbox commands, downloads reserved-page packets, reports join status, and configures P2P power-save offload.

## Important APIs/Data Structures
- Public APIs: `rtl8723e_fill_h2c_cmd`, `rtl8723e_set_fw_pwrmode_cmd`, `rtl8723e_set_fw_rsvdpagepkt`, `rtl8723e_set_fw_joinbss_report_cmd`, and `rtl8723e_set_p2p_ps_offload_cmd`.
- Internal `_rtl8723e_fill_h2c_command` serializes mailbox access with `rtlpriv->locks.h2c_lock`, `rtlhal->h2c_setinprogress`, and `rtlhal->last_hmeboxnum`.
- `reserved_page_packet` is a static 768-byte packet image containing beacon, PS-Poll, null data, and probe response pages.
- H2C payload macros come from `fw.h` and common firmware ids from `../rtl8723com/fw_common.h`.

## Control Flow
H2C command flow first checks `rtlhal->fw_ready`, copies the payload to a small aligned buffer, waits for exclusive mailbox ownership, waits for firmware to clear the current HME box, writes normal or extended mailbox bytes based on command length, rotates to the next box, and releases the in-progress flag. Reserved-page setup patches MAC/BSSID/AID fields into the static packet image, sends it with `rtl_cmd_send_packet`, then tells firmware page locations if download succeeded. P2P offload updates CTWindow/NoA hardware registers, adjusts start times against TSF, fills `p2p_ps_offload`, and sends an H2C command.

## Dependencies
The file depends on rtlwifi core/base/PCI, `reg.h`, `def.h`, `fw.h`, and shared RTL8723 firmware command definitions. It uses Linux SKB allocation and rtlwifi command packet sending.

## Integration Points
Power-save code calls these APIs when entering LPS, joining/leaving BSS, programming reserved pages, and changing P2P PS state. Bluetooth coexistence uses `rtl8723e_fill_h2c_cmd` extensively from `hal_btc.c` and `hal_bt_coexist.c` to tell firmware coexistence policy.

## Risks
Mailbox waits are bounded but busy-loop with microsecond delays; firmware that never clears a box drops commands. Command lengths above five bytes are unsupported by the switch. The reserved page packet is a mutable static buffer, so concurrent invocations would share state. P2P NoA start-time adjustment mutates count values while aligning to TSF.

## Test/Build Signals
Build success checks H2C macro and register definitions. Runtime signals include no H2C timeout messages, successful reserved-page download, functional LPS/P2P power save, and firmware accepting coexistence commands.

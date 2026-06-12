# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.c

## Purpose

`fw_common.c` implements shared firmware handling for RTL8192C/8188C devices: enabling firmware download, writing firmware pages/blocks, waiting for firmware readiness, sending H2C mailbox commands, firmware self-reset, power-mode commands, reserved-page packet setup, join-BSS reporting, and P2P power-save offload.

## Important APIs/Data Structures

Exported functions include `rtl92c_download_fw()`, `rtl92c_fill_h2c_cmd()`, `rtl92c_firmware_selfreset()`, `rtl92c_set_fw_pwrmode_cmd()`, `rtl92c_set_fw_rsvdpagepkt()`, `rtl92c_set_fw_joinbss_report_cmd()`, and `rtl92c_set_p2p_ps_offload_cmd()`. Important data includes `struct rtlwifi_firmware_header`, `rtlhal->pfirmware`, `rtlhal->fwsize`, `rtlhal->last_hmeboxnum`, `rtlhal->h2c_setinprogress`, `rtlps->p2p_ps_info`, `rtlhal->p2p_ps_offload`, and the static `reserved_page_packet`.

## Control Flow

Firmware download verifies a firmware buffer, strips a Realtek firmware header when present, enables MCU firmware download, writes data by page or block based on chip version/type, disables download, then polls checksum and firmware-ready bits. H2C command sending serializes on `h2c_lock`, waits for firmware to clear the current mailbox, writes normal and extension mailbox bytes for command lengths up to five, advances the mailbox index, and clears the in-progress flag. Reserved-page setup patches canned beacon/PS-Poll/null/probe-response templates with current MAC/BSSID/AID data, sends the combined skb, then tells firmware page locations. P2P offload configures CTWindow/NoA registers and sends the offload bitfield as an H2C command.

## Dependencies

It includes rtlwifi core, PCI, base, efuse, RTL8192CE register/definition headers, and `fw_common.h`. It depends on firmware memory being populated by chip-specific request code, MMIO helpers, firmware page/block write helpers, skb allocation, H2C element IDs, and mac80211/P2P state.

## Integration Points

Chip-specific software init requests firmware, then generic firmware callbacks can call `rtl92c_download_fw()`. Power-save code calls firmware power-mode, join-BSS, reserved-page, and P2P offload commands. Command packets can be sent through the chip-specific `cmd_send_packet` hook or generic `rtl_cmd_send_packet()`.

## Risks

`rtl92c_download_fw()` logs firmware readiness failure but returns `0`, which can hide download errors from callers. H2C command waits are bounded but busy-wait with microsecond delays. Reserved-page templates contain static frame bytes that must match firmware expectations and are globally mutated before skb copy. P2P NoA start-time adjustment loops on TSF and interval values.

## Test/Build Signals

Build signals include exported firmware symbols resolving for dependent drivers. Runtime signals are successful firmware load, `fw_ready` becoming true, no checksum/ready polling errors, H2C commands reaching firmware, LPS entering/exiting, reserved pages accepted after association, join-BSS reports sent, and P2P power-save behavior matching CTWindow/NoA settings.

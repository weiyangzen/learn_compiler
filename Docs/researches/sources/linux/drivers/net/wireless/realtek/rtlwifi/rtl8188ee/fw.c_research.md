# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.c

## Purpose
`fw.c` handles RTL8188EE firmware download, 8051 firmware reset, host-to-controller (H2C) mailbox command submission, firmware power-mode commands, join-BSS reporting, AP offload setup, reserved-page packet upload, and P2P power-save offload programming.

## Important APIs and Data Structures
- Exported functions: `rtl88e_download_fw()`, `rtl88e_fill_h2c_cmd()`, `rtl88e_firmware_selfreset()`, `rtl88e_set_fw_pwrmode_cmd()`, `rtl88e_set_fw_joinbss_report_cmd()`, `rtl88e_set_fw_ap_off_load_cmd()`, `rtl88e_set_fw_rsvdpagepkt()`, and `rtl88e_set_p2p_ps_offload_cmd()`.
- Static helpers implement firmware-download enablement, page writes, firmware-ready polling, H2C box arbitration, and CTWindow commands.
- `reserved_page_packet` is a static 768-byte image containing template beacon, PS-Poll, null-data, and probe-response pages.
- H2C command buffers are packed according to command-length rules: up to three payload bytes in a normal HME box and larger payloads split into normal plus extension registers.

## Control Flow
- `rtl88e_download_fw()` validates loaded firmware memory, parses the Realtek firmware header if present, resets any previously downloaded firmware, enables download mode, writes firmware pages, disables download mode, and polls for checksum/init readiness.
- `_rtl88e_fill_h2c_command()` serializes H2C mailbox access with `h2c_lock`, waits for firmware to read the selected box, writes command bytes, advances `last_hmeboxnum`, and clears the in-progress flag.
- Power-save commands build a five-byte H2C payload from `rtl_ps_ctl` fields and current mode.
- Reserved-page upload patches template packet addresses from `rtl_mac`, sends the aggregate packet through `rtl_cmd_send_packet()`, then reports reserved-page page numbers to firmware.
- P2P offload configures CTWindow/NoA registers, computes NoA start time relative to TSF, updates `rtlhal->p2p_ps_offload`, and sends the offload H2C command.

## Dependencies
- Includes rtlwifi `wifi.h`, `pci.h`, `base.h`, `core.h`, `efuse.h` and rtl8188ee `reg.h`, `def.h`, `fw.h`.
- Uses shared helpers `rtl_fw_page_write()`, `rtl_fill_dummy()`, `rtl_cmd_send_packet()`, register accessors, skb allocation, and firmware-header structure `struct rtlwifi_firmware_header`.
- Relies on H2C IDs and packing macros from `fw.h`, plus packet header setters from core rtlwifi headers.

## Integration Points
- `hw.c` calls `rtl88e_download_fw()` during `rtl88ee_hw_init()` before marking `fw_ready`.
- `hw.c` routes `HW_VAR_H2C_FW_PWRMODE`, join-BSS report, keep-alive, and P2P offload hardware variables into these functions.
- Rate-mask updates in `hw.c` send `H2C_88E_RA_MASK` via `rtl88e_fill_h2c_cmd()`.
- Firmware low-power clock logic in `hw.c` depends on power-state constants defined in `fw.h` and H2C power-mode setup here.

## Risks
- `rtl88e_download_fw()` logs firmware readiness errors but returns `0` unconditionally after `_rtl88e_fw_free_to_go()`, which can mask firmware download failure from callers.
- H2C waiting loops are bounded but busy-wait with microsecond delays; firmware mailbox stalls can add latency.
- Reserved-page packets are static templates patched in place, so concurrent reserved-page uploads would share mutable global packet content.
- P2P NoA programming mutates count/start fields and assumes at most two NoA descriptors, matching hardware limits.

## Test/Build Signals
- Build should cover firmware header parsing, H2C command IDs, skb allocation paths, and pointer casts in command packing.
- Runtime signals include `COMP_FW`, `COMP_CMD`, `COMP_POWER`, and firmware readiness messages from `REG_MCUFWDL` polling.
- Hardware tests should verify firmware download, LPS enter/leave, association reserved-page upload, AP offload, keep-alive, and P2P CTWindow/NoA behavior.

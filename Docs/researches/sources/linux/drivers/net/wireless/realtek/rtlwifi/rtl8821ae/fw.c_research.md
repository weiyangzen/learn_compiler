# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.c

## Purpose

`fw.c` implements RTL8821AE/RTL8812AE firmware download, firmware self-reset, host-to-controller (H2C) command submission, power-save command construction, WoWLAN/AOAC firmware configuration, reserved-page packet upload, P2P power-save offload setup, and C2H rate-adaptation report handling. It is the bridge between driver state and the firmware mailbox/register protocol.

## Important APIs and Data Structures

- Firmware download is exposed through `rtl8821ae_download_fw()`. Static helpers `_rtl8821ae_enable_fw_download()`, `_rtl8821ae_write_fw()`, `_rtl8821ae_fw_free_to_go()`, and `_rtl8821ae_wait_for_h2c_cmd_finish()` handle MCU download-mode bits, paged writes, checksum/ready polling, and remote-wakeup preconditions.
- H2C submission is exposed through `rtl8821ae_fill_h2c_cmd()`. It validates `rtlhal->fw_ready`, copies the payload into an 8-byte temporary buffer, and calls `_rtl8821ae_fill_h2c_command()` to acquire `h2c_lock`, wait for any in-progress mailbox write, choose one of four HME boxes, wait for firmware to clear the selected box, write normal and extended mailbox registers, and advance `rtlhal->last_hmeboxnum`.
- Firmware command builders include `rtl8821ae_set_fw_pwrmode_cmd()`, `rtl8821ae_set_fw_media_status_rpt_cmd()`, `rtl8821ae_set_fw_ap_off_load_cmd()`, `rtl8821ae_set_fw_wowlan_mode()`, `rtl8821ae_set_fw_remote_wake_ctrl_cmd()`, `rtl8821ae_set_fw_keep_alive_cmd()`, `rtl8821ae_set_fw_disconnect_decision_ctrl_cmd()`, and `rtl8821ae_set_fw_global_info_cmd()`.
- Reserved-page support is implemented with two large static packet templates: `reserved_page_packet_8821[TOTAL_RESERVED_PKT_LEN_8821]` and `reserved_page_packet_8812[TOTAL_RESERVED_PKT_LEN_8812]`. `rtl8821ae_set_fw_rsvdpagepkt()` uses 256-byte pages and `rtl8812ae_set_fw_rsvdpagepkt()` uses 512-byte pages.
- Page IDs such as `BEACON_PG`, `PSPOLL_PG`, `NULL_PG`, `QOSNULL_PG`, `BT_QOSNULL_PG`, `ARPRESP_PG`, `REMOTE_PG`, and `GTKEXT_PG` describe locations inside the reserved packet templates.
- P2P offload uses `struct rtl_p2p_ps_info` and `struct p2p_ps_offload_t` through `rtl8821ae_set_p2p_ps_offload_cmd()`, which programs NoA descriptor registers and then sends `H2C_8821AE_P2P_PS_OFFLOAD`.
- C2H handling is limited here to `rtl8821ae_c2h_ra_report_handler()`, which extracts the reported rate, updates `rtlhal->current_ra_rate`, and calls `rtl8821ae_dm_update_init_rate()`.

## Control Flow

Firmware download begins by querying `HAL_DEF_WOWLAN` and waiting for previous H2C traffic to finish when remote wakeup is supported. `rtl8821ae_download_fw()` chooses either normal firmware (`rtlhal->pfirmware`, `rtlhal->fwsize`) or WoWLAN firmware (`rtlhal->wowlan_firmware`, `rtlhal->wowlan_fwsize`), records version/subversion from `struct rtlwifi_firmware_header`, skips the header if its signature matches RTL8812 or RTL8821, resets existing firmware if MAC function is enabled and `REG_MCUFWDL` indicates firmware was already loaded, enables download mode, writes the image page by page, disables download mode, then polls for checksum and firmware-ready bits. The function logs failure but returns `0` after attempting `_rtl8821ae_fw_free_to_go()`, except for missing firmware buffers where it returns `1`.

H2C command flow is serialized by `rtlhal->h2c_setinprogress` under `h2c_lock`. `_rtl8821ae_fill_h2c_command()` waits up to roughly 1000 iterations of 100 microseconds for another writer, then repeatedly targets `last_hmeboxnum`. It maps box numbers 0..3 to `REG_HMEBOX_*` and `REG_HMEBOX_EXT_*`, checks whether firmware has read the previous command via `REG_HMETFR`, writes a payload of up to 7 bytes, and wraps the next mailbox index back to zero. Payloads of 1..3 bytes use only the base box; 4..7 byte commands use the extended box for bytes after the first three.

Power-save command construction in `rtl8821ae_set_fw_pwrmode_cmd()` derives RLBM, awake interval, smart PS, firmware power state, and byte 5 from the requested mode, P2P status, and Bluetooth coexistence callbacks. The command is recorded by BT coexistence when available, then sent as `H2C_8821AE_SETPWRMODE`.

WoWLAN/AOAC commands are short H2C payload builders. `rtl8821ae_set_fw_wowlan_mode()` enables pattern and magic-packet triggers from `ppsc->wo_wlan_mode`; `rtl8821ae_set_fw_remote_wake_ctrl_cmd()` enables ARP/GTK/RealWoWv2 offloads; `rtl8821ae_set_fw_keep_alive_cmd()` sends a 10-second keep-alive period; `rtl8821ae_set_fw_disconnect_decision_ctrl_cmd()` enables firmware-side disconnect checks; and `rtl8821ae_set_fw_global_info_cmd()` sends pairwise/group encryption algorithms for AOAC.

Reserved-page upload patches MAC addresses, BSSID, association ID, and AOAC locations into the static packet templates. The function allocates an skb sized for beacon-only, normal reserved pages, or full WoWLAN/AOAC pages, copies the template, sends it via `rtl_cmd_send_packet()`, and, on success, tells firmware the page locations with `H2C_8821AE_RSVDPAGE` and optionally `H2C_8821AE_AOAC_RSVDPAGE`.

P2P power-save offload handles disable, enable, scan, and scan-done states. Enable configures CTWindow when present, writes up to two NoA descriptors to hardware registers, advances stale start times relative to the current TSF, resets the P2P circuit if oppPS or NoA is active, fills role/discovery bits, and submits the offload structure as an H2C command.

## Dependencies

The file includes `../wifi.h`, `../pci.h`, `../base.h`, `../core.h`, `../efuse.h`, `reg.h`, `def.h`, `fw.h`, and `dm.h`. It depends on firmware blobs already loaded into `rtlhal`, register definitions, mailbox registers, endian helpers, `rtl_fw_page_write()`, `rtl_fill_dummy()`, `rtl_cmd_send_packet()`, skb allocation helpers, 802.11 frame field setters, Bluetooth coexistence callbacks, and DM rate-update routines.

It also depends heavily on macros from `fw.h` for H2C command lengths, IDs, and bit packing. Register access is performed through `rtl_read_byte()`, `rtl_read_dword()`, `rtl_write_byte()`, and `rtl_write_dword()`.

## Integration Points

- Driver probe/startup calls `rtl8821ae_download_fw()` before setting `rtlhal->fw_ready` and sending H2C commands.
- Power-management paths call the firmware power-mode, WoWLAN, remote-wake, keep-alive, disconnect-decision, AOAC global-info, and reserved-page functions.
- AP mode can use `rtl8821ae_set_fw_ap_off_load_cmd()` to offload hidden-SSID and AP behavior flags.
- P2P code calls `rtl8821ae_set_p2p_ps_offload_cmd()` as P2P state changes.
- Firmware C2H processing dispatches RA reports to `rtl8821ae_c2h_ra_report_handler()`, which bridges back into `dm.c` transmit-power tracking.
- BT coexistence integrates with LPS command generation by overriding mode and recording the resulting power-mode payload.

## Risks

- `rtl8821ae_download_fw()` logs `_rtl8821ae_fw_free_to_go()` errors but still returns `0` after the attempt, which can make callers believe firmware is ready unless they inspect `fw_ready` elsewhere.
- H2C command lengths above 7 bytes are unsupported by the mailbox writer, but the public wrapper accepts `u32 cmd_len` without a local upper-bound check before `memcpy(tmp_cmdbuf, cmdbuffer, cmd_len)` into an 8-byte buffer.
- `_rtl8821ae_fill_h2c_command()` uses busy waits and delays while coordinating with firmware; failures fall through with debug logs but no returned status to the caller.
- Reserved-page packet templates are global mutable arrays. The upload routines patch addresses and association state in place, so concurrent uploads or multiple devices could interfere if not serialized by higher layers.
- The reserved-page routines allocate skbs and return silently on allocation failure; firmware page-location commands are only sent after packet-send success.
- P2P NoA handling mutates `p2pinfo->noa_count_type[i]` while advancing start times, which may surprise other users of the P2P state.
- A non-printable control character appears in a comment near `Get Current TSF value`; harmless for compilation, but it is a source hygiene signal.

## Test and Build Signals

Compile coverage should validate command-length macros, firmware-header structures, H2C bit-packing macros, skb helpers, and all register constants. Runtime validation should check normal and WoWLAN firmware download, firmware-ready polling timeout behavior, H2C mailbox contention, command lengths 1 through 7, LPS behavior with and without BT coexistence, reserved-page upload for 8821 and 8812 page sizes, WoWLAN wake triggers, AOAC encryption/offload setup, P2P CTWindow/NoA programming, and C2H RA report handling. Debug classes `COMP_FW`, `COMP_CMD`, `COMP_POWER`, `COMP_INIT`, and `COMP_ERR` provide the main observability.

# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/fw_common.c

## Purpose
This file provides common RTL8192D firmware control: firmware download gate enablement, firmware image writes, ready polling, 8051 self-reset, firmware initialization polling, and host-to-controller command mailbox writes.

## Important APIs/Data Structures
Exports include `rtl92d_is_fw_downloaded`, `rtl92d_enable_fw_download`, `rtl92d_write_fw`, `rtl92d_fw_free_to_go`, `rtl92d_firmware_selfreset`, `rtl92d_fw_init`, `rtl92d_fill_h2c_cmd`, and `rtl92d_set_fw_joinbss_report_cmd`. It uses firmware status registers `REG_MCUFWDL`, `FW_MAC0_READY`, `FW_MAC1_READY`, H2C mailbox registers, and `rtlhal->last_hmeboxnum`/`h2c_setinprogress`.

## Control Flow
Download support enables MCU firmware download, writes the image by 4 KiB pages, disables download mode, then polls checksum and ready bits. Self-reset optionally masks USB firmware interrupts, writes the reset command through `REG_HMETFR + 3`, and waits for CPU enable to clear. H2C command flow serializes with `h2c_lock`, waits for any in-progress command, chooses the next mailbox, waits until firmware has read it, writes either a short or extended payload, advances the mailbox index, and clears the in-progress flag.

## Dependencies
It depends on rtlwifi base, PCI, EFUSE, RTL8192D register and definition headers, and firmware helper APIs such as `rtl_fw_page_write` and `rtl_fill_dummy`. It uses kernel delays, spin locks, endian helpers, and error reporting.

## Integration Points
`rtl8192de/fw.c` calls the download/write/free/init sequence and uses `rtl92d_fill_h2c_cmd` for reserved-page and join-BSS reports. `hw_common.c` sends power-mode and rate-mask H2C commands. Dynamic management reports RSSI through H2C when rate masks are driver controlled.

## Risks
Mailbox locking and timeout behavior can drop firmware commands if firmware does not clear a box. The code supports 1-5 byte H2C commands only. Reset and download sequencing is hardware-specific, and dual-MAC coordination relies on external locks in callers. USB-specific branches indicate that direct H2C from atomic context can be unsafe for USB users.

## Test/Build Signals
Build requires the shared firmware header and register definitions. Runtime signals include successful firmware checksum polling, `FW_MAC0_READY`/`FW_MAC1_READY` readiness, successful H2C command logs, and no `Write H2C fail`, checksum, or 8051 reset warnings.

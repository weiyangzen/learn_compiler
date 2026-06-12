# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_drv_debug.c

## Purpose

`htc_drv_debug.c` implements debugfs and ethtool statistics for ath9k_htc. It exposes target interrupt/TX/RX stats via WMI commands, host TX/RX queue and SKB counters, TX slot bitmap state, debug mask control, common RX error stats, spectral debug integration, and base/modal EEPROM debug files.

## Important APIs/Data Structures

- Debugfs read handlers include `read_file_tgt_int_stats`, `read_file_tgt_tx_stats`, `read_file_tgt_rx_stats`, `read_file_xmit`, `read_file_skb_rx`, `read_file_slot`, `read_file_queue`, and `read_file_debug`.
- `write_file_debug` updates `common->debug_mask` from userspace.
- `ath9k_htc_err_stat_rx` feeds common RX error stats.
- Ethtool support is `ath9k_htc_get_et_strings`, `ath9k_htc_get_et_sset_count`, and `ath9k_htc_get_et_stats`.
- `ath9k_htc_init_debug` creates the debugfs directory/files and common spectral/EEPROM/debug nodes; `ath9k_htc_deinit_debug` tears down spectral debug state.

## Control Flow

When debugfs is initialized, the driver creates an ath9k_htc directory under the wiphy debugfs directory, then installs target, queue, slot, debug-mask, RX, spectral, and EEPROM files. Target-stat reads wake the HTC device, issue a WMI command that fills a big-endian response struct, restore power-save state, format counters, and copy them to userspace. Host-stat reads format counters already accumulated by TX/RX paths.

## Dependencies

The file depends on `htc.h`, debugfs, simple file operations, WMI command macros, ath9k HTC power-save helpers, common ath9k debug helpers, ethtool string/stat conventions, SKB queue lengths, bitmap formatting, and endian conversion for target responses.

## Integration Points

It integrates with optional `CONFIG_ATH9K_HTC_DEBUGFS` declarations in `htc.h`, stats increments from `hif_usb.c` and TX/RX code, common spectral debugging, common EEPROM dump helpers, and mac80211 ethtool callbacks.

## Risks

This source snapshot has an extra closing brace after `read_file_skb_rx`, which is a likely compile blocker. Target-stat reads depend on WMI command side effects filling local response structs; if the macro contract changes, formatted values may remain zero. Debugfs read paths use fixed-size buffers, so new fields must maintain bounds checks.

## Test/Build Signals

Build should cover `CONFIG_ATH9K_HTC_DEBUGFS=y`. Runtime signals include creation of all expected debugfs files, readable target stats without power-save failures, writable `debug` mask, ethtool stats count matching `ATH9K_HTC_SSTATS_LEN`, RX error counters updating, and clean debug deinit.

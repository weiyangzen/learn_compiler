# Research: sources/linux/drivers/net/wireless/realtek/rtw88/fw.c

## Purpose
`fw.c` implements the rtw88 firmware control plane: C2H event handling, H2C command construction, firmware debug dumping, reserved-page generation/download, WoW/PNO commands, beacon-filter configuration, firmware FIFO dump, channel-switch helpers, adaptivity commands, and hardware scan offload orchestration.

## Important APIs/Data Structures
- C2H handling: `rtw_fw_c2h_cmd_rx_irqsafe()`, `rtw_fw_c2h_cmd_handle()`, and `rtw_fw_c2h_cmd_isr()`.
- H2C send paths: `rtw_fw_send_h2c_command_register()`, `rtw_fw_send_h2c_command()`, and `rtw_fw_send_h2c_packet()`.
- Firmware configuration APIs include `rtw_fw_send_general_info()`, `rtw_fw_send_phydm_info()`, `rtw_fw_do_iqk()`, `rtw_fw_inform_rfk_status()`, coexistence commands, RA/RSSI commands, media status, power mode, WoW, NLO, PG info, and beacon filter commands.
- Reserved-page APIs include `rtw_add_rsvd_page_*()`, `rtw_remove_rsvd_page()`, `rtw_fw_download_rsvd_page()`, `rtw_fw_write_data_rsvd_page()`, and `rtw_send_rsvd_page_h2c()`.
- Scan offload APIs include `rtw_hw_scan_start()`, `rtw_hw_scan_offload()`, `rtw_hw_scan_complete()`, `rtw_hw_scan_abort()`, `rtw_hw_scan_status_report()`, and `rtw_hw_scan_chan_switch()`.

## Control Flow
C2H packets are received in an IRQ-safe path. Immediate events complete waiters or notify coexistence, while most packets are queued to `c2h_work`; the worker path locks `rtwdev->mutex`, verifies the device is running, and dispatches by command ID. RA reports update per-station rate info, beacon-filter notifications call mac80211 CQM/connection-loss hooks, and extended HALMAC packets feed scan status/channel-switch handling.

H2C commands are built as either register mailbox commands or 32-byte packet commands. Both require `rtwdev->mutex`; mailbox commands poll `REG_HMETFR` for a free box, write extended then base words, and rotate `last_box_num`. Packet commands stamp the H2C sequence and send through `rtw_hci_write_data_h2c()`.

Reserved pages are gathered from active VIF lists, synthesized through mac80211 frame builders, optionally prefixed with TX descriptors, packed on firmware page boundaries, and downloaded via the reserved-page write path. After the bulk download, the beacon is downloaded again so the firmware-visible beacon descriptor is correct. H2C location commands then tell firmware where PS-poll, null, QoS-null, probe-response, PG, NLO, and scan packets live.

Hardware scan offload starts by stopping queues, flushing HCI/MAC queues, choosing a scan MAC address, and relaxing the BSSID beacon filter. It then downloads per-band probe requests and a channel list into reserved firmware memory before sending the scan-offload H2C packet. Firmware C2H status completes or aborts the scan, restores operation channel state, wakes queues, and notifies mac80211.

## Dependencies
Within the listed subset, this file relies heavily on `fw.h` for command IDs, packet formats, bitfield setters, reserved-page structures, and prototypes; `mac.h` for FIFO/reserved-page constants and MAC queue helpers; `debug.h` for diagnostics; and HCI helpers for H2C/reserved-page writes. It also integrates with listed `mac80211.c` through scan, beacon, key, and interface workflows.

## Integration Points
`mac80211.c` calls firmware functions when associations change, keys are updated, beacons change, WoW/scan operations start, and station rate state changes. `mac.c` sets up H2C queues and reserved FIFO layout that this file uses. `debug.c` can inject H2C commands and dump reserved pages through this layer. Firmware C2H events feed rate control, coexistence, power-save, scan, and beacon-loss behavior.

## Risks
Firmware command layout is bitfield-heavy; incorrect lengths, locations, or sequence values can silently desynchronize host and firmware. Reserved-page packing is sensitive to page size, TX descriptor size, first-page beacon/dummy rules, and available reserved page count. Hardware scan offload mutates queue state, channel state, and beacon filters, so abort/error paths must restore them. Several paths require `rtwdev->mutex` and use `lockdep_assert_held()`; calling them unlocked is a correctness risk.

## Test/Build Signals
Build signals include clean compilation of all `fw.h` bitfield macros and matching exported prototypes. Runtime signals include successful H2C mailbox polling, no `failed to send h2c command` logs, successful reserved-page downloads, valid firmware FIFO dumps for supported chips, RA reports updating station tx bitrate, beacon-filter CQM events reaching mac80211, and hardware scan completion/abort callbacks matching firmware reports.

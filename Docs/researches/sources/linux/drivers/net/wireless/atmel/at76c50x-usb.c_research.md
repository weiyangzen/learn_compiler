# Research: sources/linux/drivers/net/wireless/atmel/at76c50x-usb.c

## Purpose
This file implements the Atmel AT76C503/AT76C505 USB 802.11b wireless driver. It binds many USB product IDs to a board type, loads and parses the matching binary firmware, downloads internal and external firmware images over USB control transfers, initializes the device, and exposes the adapter to mac80211 as a 2.4 GHz station-capable device.

## Important APIs and Data Structures
The central runtime object is `struct at76_priv`, allocated as `ieee80211_hw` private data and used by every USB, firmware, workqueue, tasklet, and mac80211 callback. The file owns the `firmwares[]` table, `dev_table[]` USB ID table, the `at76_ops` mac80211 operations, the static rate/channel tables, and the USB driver object `at76_driver`.

Important API groups are firmware helpers (`at76_load_firmware`, `at76_load_internal_fw`, `at76_usbdfu_download`, `at76_load_external_fw`), device command helpers (`at76_set_card_command`, `at76_wait_completion`, `at76_set_mib`), data path handlers (`at76_mac80211_tx`, `at76_mac80211_tx_callback`, `at76_submit_rx_urb`, `at76_rx_tasklet`), and mac80211 control callbacks (`at76_mac80211_start`, `at76_mac80211_stop`, `at76_hw_scan`, `at76_config`, `at76_bss_info_changed`, `at76_set_key`).

## Control Flow
Module initialization registers the USB driver and the TX LED trigger. Probe loads the firmware into kernel memory, checks device operating mode, possibly downloads the internal firmware and exits so the device can reset, optionally downloads external firmware, allocates `struct at76_priv`, sets interface data, and registers mac80211 hardware through `at76_init_new_device`.

Starting the mac80211 device submits the RX URB, sends a startup command with card configuration, powers the radio, applies MIB settings, and starts monitor-style scanning on the configured channel. TX wraps the 802.11 frame in an Atmel TX header, computes USB padding, submits one bulk URB, and reports status back to mac80211 from the completion callback. RX completion schedules a tasklet, strips the Atmel RX header, fills `ieee80211_rx_status`, guesses scan frequency from beacon/probe-response DS parameters when needed, and resubmits RX.

Scan requests stop queues, send `CMD_SCAN`, poll command status with delayed work, optionally rejoin a known BSSID, complete the mac80211 scan, and wake queues. Disconnect clears USB interface data, kills work/data paths through unregister and URB cleanup, releases buffers, deletes the LED timer, and frees `ieee80211_hw`.

## Dependencies
The file depends on Linux USB core, firmware loader, LED triggers, tasklets/workqueues/timers, skbuffs, and mac80211/cfg80211 APIs. It depends on `at76c50x-usb.h` for all firmware, MIB, command, board, and private-state layouts. Runtime operation also depends on external firmware files named by `MODULE_FIRMWARE`.

## Integration Points
The USB subsystem enters through `at76_probe` and `at76_disconnect`; mac80211 enters through `at76_ops`; the LED subsystem uses the `at76_usb-tx` trigger; cfg80211/mac80211 receive scan completion, RX frames, TX status, key setup, channel configuration, and interface lifecycle events. Device firmware and hardware configuration are integrated through vendor control requests and Atmel command/MIB protocols.

## Risks
Firmware handling trusts parsed offsets and sizes after minimal header validation and does not check the firmware CRC. The driver serializes most device commands with `priv->mtx`, but `at76_configure_filter` updates `priv->promisc` atomically without that lock by design. TX has only one outstanding URB and drops an authentication frame after queuing join work as a workaround for missing early BSSID notification. Scan completion lacks a maximum timeout. USB unplug paths rely on `device_unplugged`, work cancellation, URB killing, and tasklet killing being correctly ordered.

## Test and Build Signals
Build coverage requires the Atmel USB wireless driver option and mac80211/USB/firmware-loader support. Useful runtime signals are successful firmware request/download messages, `ieee80211_register_hw` success, reported firmware and regulatory domain, RX URB resubmission, scan completion, and clean disconnect. Debugging is controlled by the `debug` module parameter and the many `DBG_*` bit masks.

# Research: sources/linux/drivers/net/wireless/realtek/rtw89/usb.c

## Purpose
This file implements the rtw89 USB HCI transport. It provides vendor register access, TX submission over bulk URBs, RX aggregation parsing, MAC pre/post initialization, L1 recovery hooks, endpoint parsing, probe setup, and disconnect teardown.

## Important APIs/Data Structures
Public APIs are `rtw89_usb_probe()` and `rtw89_usb_disconnect()`. The main transport operations are collected in `static const struct rtw89_hci_ops rtw89_usb_ops`. USB-private state is `struct rtw89_usb`, with RX control blocks, TX queues, endpoint pipes, a vendor-request buffer, workqueue, and URB anchor. RX/TX callbacks use `struct rtw89_usb_rx_ctrl_block` and `struct rtw89_usb_tx_ctrl_block`.

## Control Flow
Probe allocates `rtw89_dev` with USB private state, installs HCI ops, parses endpoints, initializes TX/RX resources, initializes core/chip info, registers the core, starts RX URBs, and marks probe done. Register access flows through `rtw89_usb_vendorreq()` with retry and unplug detection. TX write pushes an rtw89 descriptor, enqueues by DMA channel, and `tx_kick_off` submits bulk URBs. TX completion removes descriptors, reports mac80211 status or rtw89 TX report status, decrements inflight counters, and frees the control block. RX completion queues aggregate buffers to RX work, which walks each descriptor/payload pair, allocates per-frame SKBs, and calls `rtw89_core_rx()`. Disconnect cancels RX/TX URBs, unregisters/deinitializes core, frees queues and buffers, clears interface data, and frees hw.

## Dependencies
The implementation depends on Linux USB core, mac80211 TX status APIs, rtw89 core allocation/register APIs, chip descriptor fill/query callbacks, TX report helpers, HCI reset/intr control, MAC registers, and chip-specific USB register definitions.

## Integration Points
`rtw89_hci_ops` connects this transport to generic rtw89 core paths. The USB module exports probe/disconnect for chip-specific USB device-id modules. SER uses `.mac_lv1_rcvy` to reset USB RX/TX on L1 recovery. Firmware commands use the special CH12 path and a 512-byte padding workaround.

## Risks
USB error handling marks devices unplugged after repeated I/O failures or fatal URB statuses; false positives can stop the device, while missed errors can keep resubmitting dead URBs. RX aggregation parsing depends on descriptor offsets and chip alignment. TX completion must correctly strip variable descriptor sizes before status reporting. Probe unwind ordering must match allocation ordering.

## Test/Build Signals
Build signals include successful linkage of all HCI ops and USB symbols. Runtime signals include endpoint parse success, register vendor requests succeeding without continual I/O errors, RX work delivering frames to core, TX inflight counters draining, and clean disconnect without URB leaks.

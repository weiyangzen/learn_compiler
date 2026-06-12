# Research: sources/linux/drivers/net/wireless/ath/ath9k/hif_usb.c

## Purpose

`hif_usb.c` is the USB host-interface transport for ath9k_htc devices. It matches USB IDs, loads/downloads firmware, allocates and manages TX/RX/control URBs, implements the `ath9k_htc_hif` transport callbacks, frames HTC packets for USB stream mode, parses received stream packets, handles suspend/resume, and tears devices down on disconnect.

## Important APIs/Data Structures

- `ath9k_hif_usb_ids` binds supported AR9271/AR7010/AR9280/AR9287 USB devices and a storage-mode eject ID.
- `hif_usb` is the transport vtable with `.start`, `.stop`, `.sta_drain`, and `.send`.
- TX paths use `struct hif_usb_tx`, pooled `struct tx_buf`, `hif_usb_send_tx`, `__hif_usb_tx`, and URB callbacks `hif_usb_tx_cb`, `hif_usb_mgmt_cb`, and `hif_usb_regout_cb`.
- RX/control paths use `struct rx_buf`, `ath9k_hif_usb_rx_stream`, `ath9k_hif_usb_rx_cb`, and `ath9k_hif_usb_reg_in_cb`.
- URB lifetime is managed by `ath9k_hif_usb_alloc_urbs`, per-class alloc/dealloc helpers, USB anchors, and `ath9k_hif_usb_dealloc_urbs`.
- Firmware flow uses `ath9k_hif_request_firmware`, `ath9k_hif_usb_firmware_cb`, `ath9k_hif_usb_download_fw`, and fallback firmware-name selection.
- Probe/disconnect/PM entry points are `ath9k_hif_usb_probe`, `ath9k_hif_usb_disconnect`, suspend/resume callbacks, `ath9k_hif_usb_init`, and `ath9k_hif_usb_exit`.

## Control Flow

Probe verifies endpoint numbers, ejects storage-mode devices when needed, allocates `hif_device_usb`, then starts an asynchronous firmware request. The firmware callback may fall back through supported minor versions, allocates the HTC handle, downloads firmware by USB control transfers, allocates URBs, initializes HTC hardware, marks the device ready, and completes `fw_done`. Runtime TX queues aggregate normal/AMPDU SKBs into stream-mode TX buffers while management/beacon frames bypass the pool. RX bulk URBs are continuously resubmitted and parsed into packet SKBs for HTC. Disconnect waits for firmware completion, deinitializes HTC, optionally reboots the USB device, and frees state.

## Dependencies

The file depends on `htc.h` and through it the HTC host layer, WMI, hif_usb definitions, Linux USB core, firmware loader, SKB APIs, completions, anchors, spinlocks, and PM callbacks. It calls ath9k_htc hardware allocation/init/free/deinit/resume/suspend and HTC RX/TX completion functions.

## Integration Points

This is the lower transport under ath9k_htc. It registers a USB driver at module init, exposes USB pipes to HTC, sends completed RX packets to `ath9k_htc_rx_msg`, reports TX completions to `ath9k_htc_txcompletion_cb`, and passes the `hif_usb` vtable into `ath9k_htc_hw_alloc`.

## Risks

This source snapshot has an unreachable duplicate `return` in `hif_usb_tx_cb`, which may only warn, but other malformed patterns should be checked by compilation. Runtime risks center on asynchronous lifetime: firmware callbacks racing disconnect, anchored URB shutdown, pending TX buffer ownership, and partial RX stream reconstruction through `remain_skb`. `__hif_usb_tx` uses `BUG_ON(!nskb)`, making queue accounting corruption fatal.

## Test/Build Signals

Build signals include successful USB driver compilation with PM enabled and disabled. Runtime signals include firmware fallback logs, successful firmware transfer, URB allocation success, device ready completion, TX/RX debug counters, clean disconnect without leaked URBs, storage-mode eject behavior, and suspend/resume firmware reload plus HTC resume success.

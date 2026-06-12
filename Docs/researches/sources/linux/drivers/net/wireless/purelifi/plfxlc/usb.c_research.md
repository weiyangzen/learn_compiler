# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/usb.c

## Purpose
This file implements the PLFXLC USB transport, USB driver registration, probe/disconnect lifecycle, RX URB management, async/sync TX request submission, station data queues, firmware download orchestration, timers, reset handling, and optional power-management hooks.

## Important APIs/Data Structures
The USB ID table matches pureLiFi X, XC, and XL devices. Runtime state is `struct plfxlc_usb`, with nested `struct plfxlc_usb_rx` and `struct plfxlc_usb_tx`. Key functions include `probe()`, `disconnect()`, `plfxlc_usb_init()`, `plfxlc_usb_release()`, `plfxlc_usb_enable_rx()`, `plfxlc_usb_disable_rx()`, `plfxlc_usb_enable_tx()`, `plfxlc_usb_disable_tx()`, `plfxlc_usb_wreq()`, `plfxlc_usb_wreq_async()`, `plfxlc_tx_urb_complete()`, and `plfxlc_send_packet_from_data_queue()`.

## Control Flow
Probe allocates mac80211 hardware, uploads MAC/serial, registers hardware, downloads XL firmware or FPGA image, resets USB configuration, switches radio on, sets rate, writes MAC, enables RX/TX, initializes station queues, starts retry and station-cleanup timers, initializes chip hardware, and marks USB initialized. RX enables five bulk URBs; completion handles normal frames by passing them to `plfxlc_mac_rx()` or interprets short status messages for FIFO/link state before resubmitting. TX data frames are queued per station and round-robin submitted through async bulk URBs.

## Dependencies
The file depends on USB core, mac80211, SKB queues, timers, unaligned helpers, firmware/chip/mac local headers, and protocol constants from `usb.h`/`intf.h`.

## Integration Points
This is the module entry point through `module_init()`/`module_exit()` and `usb_register()`. It owns handoff from USB probe to mac80211 registration, firmware download functions, chip operations, and MAC RX/TX completion callbacks.

## Risks
Probe registers mac80211 before firmware download and hardware initialization, so error paths and races need scrutiny. RX URB retry accounting increments twice in one debug path. `plfxlc_usb_wreq()` maps any bulk error to `-ENOMEM`, losing the original USB error. Station FIFO/full flags, heartbeat cleanup, and queue wake/stop logic can affect fairness and packet loss under load. PM suspend uses `pl` after converting before NULL check in one path.

## Test/Build Signals
Runtime validation includes USB probe for all supported IDs, firmware/FPGA download success, radio/rate/MAC writes, RX URB submission and resubmission, data TX queue drain, timer cleanup on disconnect, reset recovery, and module reload after `usb_reset_device()`.

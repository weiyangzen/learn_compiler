# Research: sources/linux/drivers/net/can/usb/gs_usb.c

## Purpose
`gs_usb.c` is a SocketCAN USB driver for Geschwister Schneider USB/CAN, candleLight, CANext FD, CANdebugger FD, SAINT3, and CANnectivity-compatible adapters. It binds USB interfaces, discovers device/channel capabilities, creates one CAN netdevice per firmware-reported channel, and translates between SocketCAN SKBs and the GS USB host-frame protocol.

## Important APIs and Data Structures
The USB-facing protocol is described by packed request/response structures such as `gs_host_config`, `gs_device_config`, `gs_device_mode`, `gs_device_state`, `gs_device_bittiming`, `gs_device_bt_const`, `gs_device_bt_const_extended`, `gs_device_termination_state`, and `gs_host_frame`. `gs_host_frame` has a fixed header and several flexible array payload views for classic CAN, CAN FD, timestamped frames, and LPC546xx quirk padding.

Driver state is split into `struct gs_usb`, the parent USB interface object with endpoint pipes, RX URB anchor, timestamp counter, active channel count, and flexible `canch[]`; and `struct gs_can`, the per-channel CAN netdevice state with `can_priv`, `can_rx_offload`, feature bits, host-frame TX size, TX URB anchor, active URB count, and `gs_tx_context` echo slots.

Important Linux APIs are `module_usb_driver`, `usb_control_msg_send/recv`, `usb_find_common_endpoints`, `usb_fill_bulk_urb`, `usb_submit_urb`, `usb_anchor_urb`, `alloc_candev`, `register_candev`, `open_candev`, `close_candev`, `can_rx_offload_add_manual`, CAN echo helpers, ethtool timestamp reporting, and CAN termination hooks.

## Control Flow
Probe validates bulk endpoints, sends `GS_USB_BREQ_HOST_FORMAT`, reads `GS_USB_BREQ_DEVICE_CONFIG`, allocates the parent object, and iterates channels through `gs_make_candev()`. Per-channel setup reads bit timing constants, allocates and registers a CAN netdevice, maps feature bits to supported SocketCAN ctrlmodes, optionally enables termination, error counters, FD, identify, hardware timestamping, and extended data bit timing constants.

Opening a netdevice calls `open_candev()`, calculates the transmit host-frame size from CAN FD and quirk state, enables RX offload, and, for the first active channel, starts a shared pool of RX URBs. It then programs arbitration/data bittiming, maps SocketCAN ctrlmode flags into GS mode flags, enables hardware timestamp mode when supported, and sends `GS_USB_BREQ_MODE` with `GS_CAN_MODE_START`.

Transmit allocates a `gs_tx_context`, fills a `gs_host_frame` from a classic or CAN FD SKB, puts the SKB into the CAN echo ring, submits a bulk OUT URB, and stops the queue when all TX contexts are active. IN URB completion validates channel, frame length, echo id, and device presence; RX frames become CAN/CAN FD SKBs queued through RX offload, echo frames complete CAN echo accounting, and overflow flags generate CAN error SKBs.

Closing stops the queue, kills shared RX URBs when the last channel closes, kills TX URBs, resets TX contexts, sends a reset mode command, disables RX offload, and closes the CAN device. Disconnect unregisters all channel devices and frees the parent.

## Dependencies
This file depends on the Linux USB core, netdevice core, SocketCAN device helpers, CAN error frame definitions, CAN RX offload, ethtool, clocksource/timecounter support, anchors, atomics, spinlocks, and delayed work. It does not depend on other files in this work item except through shared kernel APIs and build-system selection outside the file.

## Integration Points
The USB device table exposes supported vendor/product/interface combinations to the USB core. Netdevice operations expose open, stop, start_xmit, and hardware timestamp get/set paths. Ettool operations expose LED identify and timestamp capability. SocketCAN integration includes bittiming constants, ctrlmode support, optional termination callbacks, CAN echo, error state updates, bus-off handling via error frames, and RX offload/NAPI delivery.

## Risks
Length validation is central because `gs_host_frame` uses flexible array payload views and the actual incoming size depends on FD/timestamp support. Echo-id validation protects against bad firmware, but TX accounting relies on context state staying synchronized with echo frames. Hardware timestamp handling deliberately drops a spinlock around synchronous USB control reads, so lock ordering and delayed-work lifetime are important. Multi-channel devices share RX URBs and timestamp state, so active channel accounting must stay correct across open/close failures. Device-specific quirks for CANtact Pro and LPC546xx padding can regress older firmware if feature detection changes.

## Test and Build Signals
Build coverage comes from compiling the driver with the CAN USB GS configuration enabled and from module load symbol checks for USB, CAN, and ethtool APIs. Runtime signals include successful USB probe logs, one registered CAN netdevice per channel, `ip link set canX up type can bitrate ...` success, TX echo completions, received CAN/CAN FD frames, termination get/set where supported, ethtool identify where supported, hardware timestamp reporting where supported, and clean disconnect without leaked anchored URBs.

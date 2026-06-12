# Research: sources/linux/drivers/net/can/usb/ems_usb.c

## Purpose

`ems_usb.c` is a SocketCAN USB driver for EMS Dr. Thomas Wuensche CPC-USB CAN interfaces. It binds a single CAN netdevice to the USB device, translates EMS CPC protocol messages to and from Linux `struct can_frame` skbs, manages SJA1000 controller configuration, and maintains USB bulk/interrupt URBs for receive, transmit, and device queue status.

## Important APIs/Data Structures

- USB driver entry points: `ems_usb_probe()`, `ems_usb_disconnect()`, and `module_usb_driver(ems_usb_driver)`.
- Netdevice operations: `ems_usb_open()`, `ems_usb_close()`, and `ems_usb_start_xmit()` via `ems_usb_netdev_ops`.
- CAN callbacks: `ems_usb_set_bittiming()` programs SJA1000 `btr0`/`btr1`; `ems_usb_set_mode()` restarts the controller after bus-off.
- `struct ems_usb` stores the `can_priv` first, echo skb slots, USB device/netdev pointers, RX/TX anchors, interrupt URB, synchronous command buffer, active SJA1000 params, RX DMA buffers, and the remembered device TX free-slot count.
- CPC protocol structures include `struct ems_cpc_msg`, `struct cpc_can_msg`, `struct cpc_can_params`, `struct cpc_confirm`, `struct cpc_overrun`, `struct cpc_can_error`, and `struct cpc_can_err_counter`.

## Control Flow

Probe allocates a CAN netdevice with `MAX_TX_URBS` echo slots, initializes CAN timing and supported control modes, allocates the interrupt URB, interrupt buffer, and command buffer, sends initial SJA1000 parameters with `ems_usb_command_msg()`, then registers the candev. Opening the interface first puts the controller in reset mode, calls `open_candev()`, starts RX bulk URBs and the interrupt URB in `ems_usb_start()`, enables CPC notifications for CAN messages, state changes, and bus errors, then switches to normal SJA1000 mode and starts the net queue.

RX bulk completion parses the CPC packet count from the four-byte USB header and walks each `ems_cpc_msg`. CAN and RTR frame types are converted by `ems_usb_rx_can_msg()` into SocketCAN skbs; CAN state, frame error, and overrun messages are converted by `ems_usb_rx_err()` into CAN error skbs and netdev/CAN statistics. The interrupt URB updates `free_slots` and wakes the net queue when the device TX queue has enough room.

Transmit allocates one coherent bulk URB per skb, encodes standard/extended and RTR/data CPC command messages, reserves an echo index from `tx_contexts`, queues local echo, submits the URB, and stops the net queue when the number of active TX URBs or device free slots reaches the configured threshold. The TX completion frees the coherent buffer, releases the echo skb, accounts bytes/packets, and releases the context.

Close kills interrupt/RX/TX URBs, resets TX contexts, stops the queue, writes SJA1000 reset mode, and closes the CAN device. Disconnect unregisters the netdevice, unlinks URBs, frees USB buffers, and frees the candev.

## Dependencies

This file depends on Linux USB core APIs (`usb_bulk_msg`, `usb_submit_urb`, anchors, coherent buffers), SocketCAN core helpers (`alloc_candev`, `register_candev`, `open_candev`, `alloc_can_skb`, `alloc_can_err_skb`, echo skb helpers, `can_bus_off()`), netdevice APIs, and SJA1000 register semantics encoded in local constants. It is self-contained within this file and does not share helper code with the ETAS ES58X files.

## Integration Points

- Registers as a USB driver for vendor/product IDs in `ems_usb_table`.
- Exposes a SocketCAN network interface through `register_candev()`.
- Uses ethtool timestamp-info plumbing through `ethtool_op_get_ts_info`.
- Integrates with CAN restart and bus-off handling through `do_set_mode`, `can_bus_off()`, and net queue wake/stop.
- Consumes EMS CPC firmware protocol messages over USB bulk endpoint 2 and interrupt endpoint 1.

## Risks

- URB parsing trusts protocol lengths after local boundary checks; malformed `msg->length` still causes format errors and packet drops rather than recovery.
- TX flow control depends on both host-side `active_tx_urbs` and device-reported `free_slots`; stale interrupt information can stop or wake the queue late.
- Error-state mapping from SJA1000 status is coarse and may not distinguish all warning/passive causes.
- The synchronous control command buffer is shared in `struct ems_usb`; callers are serialized by netdevice open/configuration paths, but concurrent future command paths would need locking.

## Test/Build Signals

- Build coverage should include `CONFIG_CAN_EMS_USB` or the equivalent object selection for this source, plus USB and SocketCAN core.
- Runtime smoke tests: probe/unplug, `ip link set canX up type can bitrate ...`, classic CAN RX/TX, RTR frame TX/RX, forced bus-off/restart, and high-rate TX that exercises queue stopping and interrupt-slot wakeups.
- This snapshot contains a duplicate local declaration in `ems_usb_start_xmit()` (`struct net_device_stats *stats = &netdev->stats;` appears twice), which is a compile failure signal to verify before relying on this file as buildable.
